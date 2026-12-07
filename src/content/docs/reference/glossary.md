---
title: Glossary
description: Plain-language definitions for terms used in this guide.
sidebar:
  order: 3
---

**Bridge (`vmbr0`):** Proxmox's virtual network switch. LXCs and virtual machines connect to it to reach your home network; `vmbr0` is Proxmox's default bridge.

**Clone:** An independent copy of an LXC. A full clone copies all of its storage.

**Compose:** A YAML file and Docker command for defining and running a group of containers as one stack.

**Container:** An isolated application or Linux environment that shares its host's kernel. Docker runs one container per app inside your LXC.

**DHCP:** The router service that automatically assigns network addresses.

**DHCP reservation:** A router setting that keeps the same address assigned to a particular device.

**DNS:** The service that turns names like `heimdall.tail1234.ts.net` into network addresses.

**Docker:** The engine that downloads images and runs application containers.

**Image:** A packaged, read-only application used to create a Docker container.

**IP address:** A numbered address, such as `192.168.1.50`, that identifies a device on a network.

**ISO image:** A single installer file you flash to a USB stick to boot and install an operating system like Proxmox VE.

**Keyctl:** The Proxmox LXC feature that lets an unprivileged LXC use the Linux kernel's key storage. Docker needs it to run inside the LXC.

**LXC:** The Linux container technology Proxmox uses for lightweight system containers. In this guide, "the LXC" means the Debian 13 system that runs your Docker apps.

**Nesting:** The Proxmox LXC feature that permits container technology such as Docker to run inside an LXC.

**Node:** A physical machine that Proxmox manages. Its name is the first part of the hostname entered during installation, so the server in this guide is **pve**.

**Port:** A numbered channel on an IP address so one machine can serve several apps at once, such as `:8006` for Proxmox or `:3000` for Dockhand.

**Port mapping (host:container):** A Docker setting that publishes a container's port on its host, written like `8080:80`. You reach the app at the host's address and the first port.

**Proxmox VE:** The server operating system and web interface that manages LXCs and virtual machines, storage, snapshots, and networking.

**Snapshot:** A saved point in an LXC's filesystem and configuration that you can roll back to. Later changes are discarded during rollback.

**SSH:** An encrypted connection used by VS Code and its terminal to work on another computer.

**SSH key:** A matching private and public key pair used instead of a password to sign in over SSH. You keep the private key on your everyday computer and paste the public key into the LXC.

**Stack:** The containers a single Docker Compose file starts and manages together.

**Static IP:** A network address configured directly on a device so it does not change, such as the address Proxmox saves during installation.

**Tailscale:** A service that joins your devices into a private network, called a tailnet, that works from anywhere.

**Template:** A prepared Linux filesystem Proxmox uses to create an LXC.

**TSDProxy:** A Docker app that gives each labeled container its own HTTPS address on your tailnet.

**Unprivileged container:** An LXC that runs as an ordinary user on the host. Root inside it is not root on the host, which limits the damage a mistake inside can do.

**VM:** A virtual machine that behaves like a separate computer with its own operating system and virtual hardware.

**Volume:** Persistent data stored outside a Docker container's disposable filesystem.
