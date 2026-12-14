# Role 2 — Ubuntu Sensor & Snort 3 Build Commands

## 1. Network & Promiscuous Mode
- Ubuntu Sensor (Ubuntu-Snort-NIDS): enp0s8 -> 192.168.56.20/24 (PROMISC enabled)
- Kali Tester (kali-linux-2026.3): eth0 -> 192.168.56.10/24
- Snapshots: Pre-Snort-Build, Snort3-Ready

    sudo ip link set enp0s8 promisc on
    ip addr show enp0s8

## 2. Build Dependencies

    sudo apt update && sudo apt install -y build-essential git autoconf automake libtool pkg-config cmake make g++ flex libfl-dev bison libpcap-dev libpcre2-dev libluajit-5.1-dev libssl-dev zlib1g-dev libhwloc-dev liblzma-dev libunwind-dev libdumbnet-dev uuid-dev ca-certificates && mkdir -p ~/snort_src

## 3. Build LibDAQ 3 (3.0.29.0)

    cd ~/snort_src && git clone --depth=1 https://github.com/snort3/libdaq.git && cd libdaq && ./bootstrap && ./configure --prefix=/usr/local && make -j$(nproc) && sudo make install && sudo ldconfig

## 4. Build Snort 3 (3.13.3.0)

    cd ~/snort_src && git clone --depth=1 https://github.com/snort3/snort3.git && cd snort3 && ./configure_cmake.sh --prefix=/usr/local && cd build && make -j$(nproc) && sudo make install && sudo ldconfig

## 5. Stage Config & Validate

    sudo mkdir -p /usr/local/etc/snort /usr/local/etc/rules /var/log/snort
    sudo cp ~/snort_src/snort3/lua/*.lua /usr/local/etc/snort/
    sudo touch /usr/local/etc/rules/local.rules
    /usr/local/bin/snort -V
    /usr/local/bin/snort -c /usr/local/etc/snort/snort.lua -T
