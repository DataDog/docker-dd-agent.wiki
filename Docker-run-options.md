# Docker run options

`docker run` offers a few configuration options that can be enabled to share data with the container.
While these options can be interesting for monitoring purpose (eg. process tree, network stack), they can represent a security threat if available in the container with root access.

The purpose of this document is to explain how to enable these features, and to warn about the risks of doing so.

## --privileged

>When the operator executes docker run `--privileged`, Docker will enable to access to all devices on the host as well as set some configuration in AppArmor or SELinux to allow the container nearly all the same access to the host as processes running outside containers on the host. Additional information about running with `--privileged` is available on the Docker Blog.
>
> <cite>Docker documentation</cite>

## --net=host

> Tells Docker to skip placing the container inside of a separate network stack. In essence, this choice tells Docker to **not containerize the container’s networking**!

>While container processes will still be confined to their own filesystem and process list and resource limits, a quick `ip addr` command will show you that, network-wise, they live “outside” in the main Docker host and have full access to its network interfaces. Note that this does not let the container reconfigure the host network stack — that would require `--privileged=true` — but it does let container processes open low-numbered ports like any other root process. It also allows the container to access local network services like D-bus. This can lead to processes in the container being able to do unexpected things like restart your computer. You should use this option with caution.
>
> <cite>Docker documentation</cite>



## --pid=host
>In certain cases you want your container to share the host’s process namespace, basically allowing processes within the container to see all of the processes on the system.
>
> <cite>Docker documentation</cite>

This parameter will share the process table of the host with the container. Processes running on the host would be visible to the container - running `ps -e` will illustrate that - and processes *inside* the container could interact with them, and kill some them.

**Note**: If the container is also running with `--privileged`, the security issue gets even more serious.