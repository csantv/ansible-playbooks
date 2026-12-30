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
$ sudo systemctl disable --now tuned rsyslog
$ sudo systemctl mask fwupd.service
$ sudo systemctl mask gssproxy.service
$ sudo systemctl disable --now kdump
$ sudo grubby --update-kernel=ALL --remove-args="crashkernel"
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

### Configure Network Manager

```shell
$ IPV6_IP=<some ip>/64
$ sudo nmcli connection modify "Wired connection 1" \
    connection.id public \
    ipv4.dns "1.1.1.1" ipv4.ignore-auto-dns yes \
    ipv6.method manual \
    ipv6.addresses "$IPV6_IP" \
    ipv6.gateway fe80::1 \
    ipv6.dns "2606:4700:4700::1111" ipv6.ignore-auto-dns yes
$ sudo nmcli device reapply enp7s0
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

### Extend partition & pv

```shell
$ sudo growpart /dev/vda 3
$ sudo pvresize /dev/vda3
```

### Extend lv only in control plane

```shell
$ sudo lvextend -l +100%FREE -r /dev/rootvg/rootlv
```

### Configure zram for swap

```shell
$ sudo dnf install zram-generator
$ sudo tee /etc/systemd/zram-generator.conf > /dev/null <<'EOF'
[zram0]
compression-algorithm = zstd
zram-size = ram / 2
EOF
$ sudo systemctl daemon-reload
```

### Configure nftables workers, leave nftables control plane as is

```shell
$ sudo tee /etc/nftables/host-firewall.nft > /dev/null <<'EOF'
define WAN = "enp7s0"

add table inet host_firewall
delete table inet host_firewall

table inet host_firewall {
    set oci_endpoints {
        type ipv4_addr
        elements = {
            <REDACTED>,
            <REDACTED>
        }
    }

    chain input {
        type filter hook input priority filter;
        policy accept;

        iifname $WAN jump wan_input
    }

    chain wan_input {
        # Established connections
        ct state established,related accept
        ct state invalid drop

        # ICMP
        meta l4proto { icmp, ipv6-icmp } accept

        # SSH
        tcp dport 22 accept

        # HTTP / HTTPS
        tcp dport { 80, 443 } accept

        # HTTP/3 (QUIC)
        udp dport 443 accept

        # OCI IPsec
        ip saddr @oci_endpoints udp dport { 500, 4500 } accept
        ip saddr @oci_endpoints ip protocol esp accept

        # Default deny
        counter drop
    }
}
EOF
$ sudo tee /etc/sysconfig/nftables.conf > /dev/null <<'EOF'
include "/etc/nftables/host-firewall.nft"
EOF
$ sudo nft flush ruleset
$ sudo systemctl restart nftables
```

### Configure journald

```shell
$ sudo mkdir -p /etc/systemd/journald.conf.d
$ sudo tee /etc/systemd/journald.conf.d/90-storage.conf > /dev/null <<'EOF'
[Journal]
Storage=persistent
Compress=yes
SystemMaxUse=5G
SystemKeepFree=5G
SystemMaxFileSize=64M
MaxRetentionSec=14day
EOF
$ sudo systemctl restart systemd-journald
$ sudo journalctl --flush
```

### Reboot

```shell
$ sudo reboot
```