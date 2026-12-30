### Harden SSH Config

```shell
$ sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
X11Forwarding no
MaxAuthTries 3
EOF
$ sudo systemctl restart sshd
```

### Free up resources

```shell
$ sudo tuned-adm off
$ sudo systemctl disable --now tuned rsyslog gssproxy
$ sudo systemctl mask fwupd.service
```

### Configure ZSH with GRML ZSH

```shell
$ sudo dnf install zsh wget sqlite3
$ sudo mv /etc/zshrc /etc/zshrc.bak
$ sudo mv /etc/zshenv /etc/zshenv.bak
$ sudo wget -O /etc/zshrc      https://grml.org/console/zshrc
$ sudo wget -O /etc/zshenv     https://grml.org/console/zshenv
$ wget -O .zshrc.local https://grml.org/console/zshrc.local
$ sudo chsh -s /bin/zsh admin
```

### Configure IPv6

```shell
$ IPV6_IP=<some ip>/64
$ sudo nmcli connection modify "Wired connection 1" \
    connection.id public \
    ipv6.method manual \
    ipv6.addresses "$IPV6_IP" \
    ipv6.gateway fe80::1
$ sudo nmcli connection up public
```

### Configure local IPv4

```shell
$ IPV4_IP=<some ip>/16
$ sudo nmcli connection add \
    type ethernet \
    con-name private \
    ifname enp9s0 \
    ipv4.method manual \
    ipv4.addresses "$IPV4_IP" \
    ipv4.never-default yes \
    ipv6.method disabled \
    connection.autoconnect yes
```

### Configure sysctl

90-performance.conf

```shell
$ sudo tee /etc/sysctl.d/90-performance.conf > /dev/null <<'EOF'
vm.dirty_background_bytes = 268435456
vm.dirty_bytes = 1073741824

net.core.rmem_default = 1048576
net.core.wmem_default = 1048576

net.core.rmem_max = 33554432
net.core.wmem_max = 33554432

net.ipv4.tcp_rmem = 4096 1048576 33554432
net.ipv4.tcp_wmem = 4096 1048576 33554432

net.ipv4.tcp_fastopen = 3

net.ipv4.tcp_slow_start_after_idle = 0

net.ipv4.tcp_mtu_probing = 1
net.ipv4.tcp_base_mss = 1024
EOF
$ sudo tee /etc/sysctl.d/90-kubernetes.conf > /dev/null <<'EOF'
net.ipv4.ip_forward = 1
net.ipv4.ip_unprivileged_port_start = 0
EOF
$ sudo tee /etc/sysctl.d/99-zram.conf > /dev/null <<'EOF'
vm.swappiness = 180
vm.watermark_boost_factor = 0
vm.watermark_scale_factor = 125
vm.page-cluster = 0
vm.vfs_cache_pressure = 100
EOF
$ sudo sysctl --system
```

### Configure nftables

