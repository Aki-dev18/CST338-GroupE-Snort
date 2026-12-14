# Ubuntu Sensor & Snort 3 Setup Guide

All commands below run inside the Ubuntu Server Bash shell (`snortassignment@ubuntusnort`), accessed either directly in VirtualBox or over SSH (`ssh -p 2222 snortassignment@127.0.0.1`).

## Environment Overview
| Item | Value |
| --- | --- |
| Sensor VM | `Ubuntu-Snort-NIDS` (`enp0s8`, `192.168.56.20/24`, `PROMISC` enabled) |
| Attacker / Tester VM | `kali-linux-2026.3` (`eth0`, `192.168.56.10/24`) |
| Isolated Subnet | `192.168.56.0/24` (VirtualBox Host-Only) |
| Installed Versions | `Snort++ 3.13.3.0`, `DAQ 3.0.29.0` |
| Snort Binary | `/usr/local/bin/snort` |
| Main Configuration | `/usr/local/etc/snort/snort.lua` |
| Custom Rules File | `/usr/local/etc/rules/local.rules` |
| Log Output Directory | `/var/log/snort` |
| Source Build Folder | `~/snort_src` (`libdaq` and `snort3`) |
| VirtualBox Snapshots | `Pre-Snort-Build` (14/12/2026 11:22 PM), `Snort3-Ready` (15/12/2026 12:27 AM) |

## Operating the Sensor

<img width="831" height="640" alt="image" src="https://github.com/user-attachments/assets/14a59e46-84dc-4745-b6f6-311bfe2ef902" />


1. Re-enable promiscuous mode on `enp0s8` after any VM reboot so the interface captures all traffic on the isolated subnet:

       sudo ip link set enp0s8 promisc on
       ip addr show enp0s8

   Expected result: `PROMISC` appears in the interface flags and `inet 192.168.56.20/24` is assigned.

2. Deploy updated custom rules from `03_config_rules/local.rules` and validate syntax before starting packet capture:

       sudo cp ~/CST338-GroupE-Snort/03_config_rules/local.rules /usr/local/etc/rules/local.rules
       /usr/local/bin/snort -c /usr/local/etc/snort/snort.lua -R /usr/local/etc/rules/local.rules -T

   Expected result: `Snort successfully validated the configuration (with 0 warnings)`.

3. Start Snort 3 in passive detection mode on `enp0s8` and write alerts to `/var/log/snort`:

       sudo /usr/local/bin/snort -c /usr/local/etc/snort/snort.lua -R /usr/local/etc/rules/local.rules -i enp0s8 -A alert_fast -l /var/log/snort

4. Roll back via VirtualBox Snapshots if needed: restore `Snort3-Ready` to return to the clean post-install state, or `Pre-Snort-Build` to restart from before compilation.

## Installation Reference (From Source) 

<img width="874" height="413" alt="image" src="https://github.com/user-attachments/assets/0c7485fb-2848-4d9c-b30f-f13d09815574" />


1. Install build dependencies and create the source directory:

       sudo apt update && sudo apt install -y build-essential git autoconf automake libtool pkg-config cmake make g++ flex libfl-dev bison libpcap-dev libpcre2-dev libluajit-5.1-dev libssl-dev zlib1g-dev libhwloc-dev liblzma-dev libunwind-dev libdumbnet-dev uuid-dev ca-certificates && mkdir -p ~/snort_src

2. Compile and install LibDAQ 3 (`3.0.29.0`):

       cd ~/snort_src && git clone --depth=1 https://github.com/snort3/libdaq.git && cd libdaq && ./bootstrap && ./configure --prefix=/usr/local && make -j$(nproc) && sudo make install && sudo ldconfig

3. Compile and install Snort 3 (`3.13.3.0`):

       cd ~/snort_src && git clone --depth=1 https://github.com/snort3/snort3.git && cd snort3 && ./configure_cmake.sh --prefix=/usr/local && cd build && make -j$(nproc) && sudo make install && sudo ldconfig

4. Stage default Lua configuration files, create the rules placeholder, and verify the build:

       sudo mkdir -p /usr/local/etc/snort /usr/local/etc/rules /var/log/snort
       sudo cp ~/snort_src/snort3/lua/*.lua /usr/local/etc/snort/
       sudo touch /usr/local/etc/rules/local.rules
       /usr/local/bin/snort -V
       /usr/local/bin/snort -c /usr/local/etc/snort/snort.lua -T

## Verification Checklist
- [x] `enp0s8` active with `<BROADCAST,MULTICAST,PROMISC,UP,LOWER_UP>` and `inet 192.168.56.20/24`
- [x] `/usr/local/bin/snort -V` reports `Version 3.13.3.0` and `Using DAQ version 3.0.29.0`
- [x] `/usr/local/bin/snort -c /usr/local/etc/snort/snort.lua -T` passes with `0 warnings` (`219` default `file_id` rules loaded)
- [x] VirtualBox snapshots `Pre-Snort-Build` and `Snort3-Ready` created
