# Linux Containers and Docker

Linux containers, the kernel features behind them (namespaces, cgroups, and an isolated root filesystem), container networking, and Docker commands.

## Containers and virtual machines

A virtual machine runs on a hypervisor, which presents virtual hardware to a guest operating system. Each VM boots its own kernel, so VMs take longer to start and use more memory and disk than containers.

Containers are ordinary Linux processes with isolation applied by the kernel. They share the host kernel, so containers are a form of operating system-level virtualization rather than hardware virtualization.

Three kinds of isolation can run on the same host:

- Hypervisor-based VMs, each with its own kernel.
- System containers, such as LXC, which run a full root filesystem with init and several services.
- Application containers, such as Docker containers, which usually run a single application.

It is common to run containers inside a VM. On macOS and Windows, Docker Desktop runs Linux containers inside a Linux VM.

![Virtual machines compared with Linux containers](images/vm-vs-containers.png)

Virtual machines compared with Linux containers.

A running container has at least one process. That process has its own PID inside the container (PID 1 for the first process) and a different PID on the host, where it is unique.

## Namespaces

Namespaces limit what a process can see. When a container starts, the runtime places its processes in new namespaces.

| Namespace | Isolates |
| --- | --- |
| Mount (`mnt`) | Mount points |
| Process ID (`pid`) | Process IDs |
| Network (`net`) | Interfaces, addresses, routes, firewall rules, ports |
| IPC (`ipc`) | System V IPC objects and POSIX message queues |
| UTS (`uts`) | Hostname and NIS domain name |
| User (`user`) | User and group IDs |
| Cgroup (`cgroup`) | The cgroup root seen by the process |
| Time (`time`) | Offsets of the monotonic and boot-time clocks |

Show the namespaces of the current shell:

```bash
lsns -p $$
readlink /proc/self/ns/pid
```

Two processes are in the same namespace of a given type when the link targets match, for example `pid:[4026532353]`.

Create single namespaces with `unshare`. A user namespace lets an unprivileged user do this, because the user becomes root inside the new user namespace:

```bash
# UTS: change the hostname inside the namespace only
unshare --user --map-root-user --uts bash -c 'hostname container1; hostname'

# PID: the shell becomes PID 1 and sees only its own processes
unshare --user --map-root-user --pid --fork --mount-proc ps -eo pid,comm

# Network: a new network namespace starts with only a loopback interface, which is down
unshare --user --map-root-user --net ip link

# User: the current user is mapped to root inside the namespace
id
unshare --user --map-root-user id
```

## Control groups

Control groups (cgroups) limit, account for, and prioritize the resources a group of processes can use, such as CPU time, memory, block I/O, and the number of processes.

There are two versions:

- Cgroup v1 mounts a separate hierarchy for each controller under `/sys/fs/cgroup/<controller>`.
- Cgroup v2 uses one unified hierarchy. Controllers are enabled for child cgroups through `cgroup.subtree_control`. Current distributions use v2 by default.

Check which version is mounted:

```bash
stat -fc %T /sys/fs/cgroup
cat /sys/fs/cgroup/cgroup.controllers
cat /proc/self/cgroup
```

`cgroup2fs` means cgroup v2 is mounted. On v2, `/proc/self/cgroup` shows one line starting with `0::`.

Docker sets cgroup limits from run options. On cgroup v2 the limits can be read inside the container:

```bash
docker run --rm --memory 64m --cpus 0.5 alpine cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.max
docker run --rm --pids-limit 50 alpine cat /sys/fs/cgroup/pids.max
docker run --rm --cpuset-cpus 0 alpine cat /sys/fs/cgroup/cpuset.cpus.effective
docker stats --no-stream
```

The first command prints `67108864` (64 MiB) and `50000 100000` (half of a CPU, as quota and period in microseconds).

## Root filesystem

`chroot` changes the root directory of a process, so a different set of files appears at `/`. By itself it does not isolate processes, mounts, users, or the network, and a privileged process can break out of it. Container runtimes use a mount namespace together with `pivot_root`, which swaps the root mount, so the container sees only its own filesystem.

A Docker image is a read-only filesystem with the files and code a container needs. It is stored as layers, and each Dockerfile instruction that changes the filesystem adds a layer. Starting a container adds a thin writable layer on top. The storage driver, `overlay2` by default, manages these layers.

```bash
docker history alpine
docker image inspect alpine -f '{{.RootFS.Layers}}'
docker info --format '{{.Driver}}'
```

Images are stored in and shared through a registry such as Docker Hub. A registry can also run as a container:

```bash
docker run -d --name registry -p 5000:5000 registry:2
docker tag alpine localhost:5000/alpine
docker push localhost:5000/alpine
curl http://localhost:5000/v2/_catalog
```

## Container networking

Each container normally gets its own network namespace. On the default bridge network, Docker connects it to the host with a veth pair: one end is `eth0` inside the container, and the other end is attached to the `docker0` bridge on the host. The container's default route points to `docker0`.

![Two containers connected to the docker0 bridge](images/container-networking.png)

Two containers on the default bridge network, connected to `docker0` by veth pairs.

Outbound traffic from containers is translated with source NAT (masquerade). A published port (`-p 8080:80`) adds a destination NAT rule that forwards a host port to the container port.

Network modes:

| Mode | Behavior |
| --- | --- |
| `bridge` (default) | Connected to `docker0`. Containers reach each other by IP address. Container names are not resolved. |
| User-defined bridge | Created with `docker network create`. Containers reach each other by name through Docker's embedded DNS server at `127.0.0.11`. |
| `host` | Shares the host network namespace. |
| `none` | Only a loopback interface. |
| `container:<name>` | Shares another container's network namespace. |

The legacy `--link` option adds the linked container's name to `/etc/hosts` on the default bridge. It is deprecated; use a user-defined network instead.

A container can be attached to more than one network, which gives it more than one veth interface. Several interfaces per container are used for service chaining, where traffic passes through a sequence of network functions, each in its own container.

Inspect the networks Docker creates:

```bash
docker network ls
ip -brief addr show docker0
sudo bridge link show master docker0
docker network inspect bridge --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{println}}{{end}}'
```

Use a user-defined network so containers can find each other by name:

```bash
docker network create app-net
docker run -d --name web --network app-net nginx:alpine
docker run --rm --network app-net busybox nslookup web
```

Inspect the network from inside the container, and compare its PID inside the container with its PID on the host:

```bash
docker exec web ip addr
docker exec web ip route

pid=$(docker inspect -f '{{.State.Pid}}' web)
ps -o pid,comm -p $pid
docker exec web ps -eo pid,comm
sudo lsns -p $pid -o NS,TYPE,NPROCS,PID
```

The nginx master process is PID 1 inside the container and has a different PID on the host. `lsns` shows separate mount, UTS, IPC, PID, network, and cgroup namespaces for it.

Attach a container to a second network:

```bash
docker network create app-net2
docker network connect app-net2 web
docker inspect -f '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{$v.IPAddress}} {{end}}' web
docker exec web ip link
```

Other modes:

```bash
docker run --rm --network none alpine ip link
docker run --rm --network host alpine ip link
docker run --rm --network container:web alpine ip addr
```

Build the same bridge layout by hand with network namespaces and veth pairs:

```bash
sudo ip netns add ns1
sudo ip netns add ns2
sudo ip link add br0 type bridge
sudo ip link set br0 up

sudo ip link add veth1 type veth peer name br-veth1
sudo ip link add veth2 type veth peer name br-veth2
sudo ip link set veth1 netns ns1
sudo ip link set veth2 netns ns2
sudo ip link set br-veth1 master br0
sudo ip link set br-veth2 master br0
sudo ip link set br-veth1 up
sudo ip link set br-veth2 up

sudo ip -n ns1 addr add 10.10.0.1/24 dev veth1
sudo ip -n ns2 addr add 10.10.0.2/24 dev veth2
sudo ip -n ns1 link set veth1 up
sudo ip -n ns2 link set veth2 up
sudo ip -n ns1 link set lo up
sudo ip -n ns2 link set lo up

sudo bridge link show master br0

sudo ip netns del ns1
sudo ip netns del ns2
sudo ip link del br0
```

Connect two namespaces directly with one veth pair, without a bridge:

```bash
sudo ip netns add ns1
sudo ip netns add ns2
sudo ip link add veth1 type veth peer name veth2
sudo ip link set veth1 netns ns1
sudo ip link set veth2 netns ns2
sudo ip -n ns1 addr add 10.20.0.1/24 dev veth1
sudo ip -n ns2 addr add 10.20.0.2/24 dev veth2
sudo ip -n ns1 link set veth1 up
sudo ip -n ns2 link set veth2 up
sudo ip netns exec ns1 ping -c1 10.20.0.2
sudo ip netns del ns1
sudo ip netns del ns2
```

## Docker

Docker Engine builds images and creates, starts, and stops containers. Once a container is running, its processes run directly on the host kernel and are isolated by namespaces and limited by cgroups. The low-level runtime that sets this up is `runc`, which implements the OCI runtime specification.

### Images and containers

```bash
docker version
docker pull alpine
docker run --rm alpine echo hello
docker images
```

### Run a web server

```bash
docker run -d --name site -p 8080:80 nginx:alpine
sleep 2
curl http://localhost:8080
docker ps
docker logs site
docker exec site ps -eo pid,comm
docker stop site
docker rm site
docker ps -a
```

### Build an image from a Dockerfile

A Dockerfile lists the steps used to build an image, similar to a makefile. Building production images from a Dockerfile keeps the build repeatable. Save this file as `Dockerfile` in an empty directory:

```dockerfile
FROM alpine:3.21
RUN apk add --no-cache curl
CMD ["curl", "--version"]
```

```bash
docker build -t demo .
docker run --rm demo
```

### Wait for a container to finish

`docker wait` blocks until a container stops and prints its exit code. For example, wait for one container to finish transcoding a video before starting another container that streams it.

```bash
docker run -d --name transcode alpine sh -c 'sleep 3'
docker wait transcode
docker run -d --name stream nginx:alpine
```

### Resource limits and other options

```bash
docker run -d --name limited --memory 256m --cpus 1 nginx:alpine
docker run --rm --hostname web1 alpine hostname
docker run --rm --user 1000:1000 alpine id
docker run --rm --read-only alpine touch /x
docker run --rm -v app-data:/data alpine sh -c 'echo hi > /data/f; cat /data/f'
```

The read-only container cannot create `/x` and reports `Read-only file system`.

### Clean up

```bash
docker stop limited stream registry web
docker rm limited stream registry transcode web
docker volume rm app-data
docker network rm app-net app-net2
```

## Related projects

- LXC provides system containers built on namespaces and cgroups.
- OpenVZ is an early Linux container project.
- `runc` is the reference OCI runtime. Docker uses it through containerd.
- Kubernetes orchestrates containers across a cluster of hosts.

## References

- [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html)
- [Control Group v2, Linux kernel documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [ip-netns(8)](https://man7.org/linux/man-pages/man8/ip-netns.8.html)
- [Docker network drivers](https://docs.docker.com/engine/network/)
- [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Legacy container links](https://docs.docker.com/engine/network/links/)
- [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [OverlayFS storage driver](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)

## License

MIT. See [LICENSE](LICENSE).
