Welcome to the RISCV-on-PYNQ-Z2 wiki!

# Q & A

1. Question1--E: Failed to fetch http://mirrors.163.com/ubuntu/dists/jammy/main/binary-armhf/Packages  404  Not Found [IP: 60.191.80.15 80]?
Answer: the system of PYNQ-Z2 img 3.0 is Ubuntu 22.04 jammy, so we should replace apt source `/etc/apt/source.list.d/multistrap-jammy.list`
```bash
deb http://mirrors.163.com/ubuntu-ports/ jammy main restricted universe multiverse
deb http://mirrors.163.com/ubuntu-ports/ jammy-security main restricted universe multiverse
deb http://mirrors.163.com/ubuntu-ports/ jammy-updates main restricted universe multiverse
deb http://mirrors.163.com/ubuntu-ports/ jammy-proposed main restricted universe multiverse
deb http://mirrors.163.com/ubuntu-ports/ jammy-backports main restricted universe multiverse
deb-src http://mirrors.163.com/ubuntu-ports/ jammy main restricted universe multiverse
deb-src http://mirrors.163.com/ubuntu-ports/ jammy-security main restricted universe multiverse
deb-src http://mirrors.163.com/ubuntu-ports/ jammy-updates main restricted universe multiverse
deb-src http://mirrors.163.com/ubuntu-ports/ jammy-proposed main restricted universe multiverse
deb-src http://mirrors.163.com/ubuntu-ports/ jammy-backports main restricted universe multiverse
```