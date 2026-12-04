# 01 — Swift Infrastructure Plan & Handover (`swift01`)

> **CS223 Term Project — OpenStack Swift Bonus (Swift All-in-One / SAIO)**  
> **ผู้รับผิดชอบหลัก:** สมาชิกคนที่ 1 — Infrastructure & Storage (`swift01`)  
> **ส่งต่องานให้:** สมาชิกคนที่ 2 (Installation & Deployment) และ สมาชิกคนที่ 3 (Testing, Administration & Documentation)  
> **ขอบเขต:** Standalone SAIO Lab บน VM แยก ไม่กระทบ `controller01` (`192.168.1.160`) และ `compute01` (`192.168.1.7`)  
> **สถานะเอกสาร:** งานส่วน Infrastructure & Storage ของคนที่ 1 **เสร็จสมบูรณ์แล้ว (4 ธันวาคม 2026)** — พร้อมส่งต่อให้คนที่ 2 ติดตั้ง Swift SAIO และสร้าง Ring

> [!IMPORTANT]
> เอกสารนี้จัดเก็บใน **Public GitHub Repository** ห้ามใส่รหัสผ่าน, Token, SSH Private Key หรือข้อมูลลับใด ๆ ลงในไฟล์ Markdown, Script และภาพแคปหน้าจอ ให้ส่งข้อมูลการเข้าถึงและบัญชีทดสอบผ่านช่องทางส่วนตัวเท่านั้น

[← กลับหน้า README](../README.md) · [Architecture เดิม](../docs/02-architecture.md) · [Handover ระบบหลัก](../docs/07-handover.md)

---

## สารบัญ

1. [ภาพรวมและสิ่งที่กำหนดร่วมกันของทีม (Shared Agreements)](#1-ภาพรวมและสิ่งที่กำหนดร่วมกันของทีม-shared-agreements)
2. [Phase 0 — ยืนยันขอบเขตและข้อตกลงก่อนเริ่มงาน](#2-phase-0--ยืนยันขอบเขตและข้อตกลงก่อนเริ่มงาน)
3. [Phase 1 — สร้าง VM `swift01`, Network, Security Group, Hostname และ NTP](#3-phase-1--สร้าง-vm-swift01-network-security-group-hostname-และ-ntp)
4. [Phase 2 — เตรียม Storage 4 Partitions (`vdb1`–`vdb4`), XFS, Auto-Mount และทดสอบ `xattr`/Reboot](#4-phase-2--เตรียม-storage-4-partitions-vdb1vdb4-xfs-auto-mount-และทดสอบ-xattrreboot)
5. [จุดส่งต่องานและข้อควรระวังสำหรับคนที่ 2 และคนที่ 3 (Handover Guide)](#5-จุดส่งต่องานและข้อควรระวังสำหรับคนที่-2-และคนที่-3-handover-guide)
6. [แผนการเก็บหลักฐาน (Evidence) และสคริปต์วิดีโอส่วน Infrastructure (2–3 นาที)](#6-แผนการเก็บหลักฐาน-evidence-และสคริปต์วิดีโอส่วน-infrastructure-23-นาที)
7. [Checklist ส่งมอบงานของคนที่ 1 (Definition of Done)](#7-checklist-ส่งมอบงานของคนที่-1-definition-of-done)

---

## 1. ภาพรวมและสิ่งที่กำหนดร่วมกันของทีม (Shared Agreements)

```mermaid
flowchart TB
    USER["สมาชิกทีม (Windows / WSL)<br/>SSH / SSH Tunnel (-L 8080:127.0.0.1:8080)"]
    CTRL["controller01 (192.168.1.160)<br/>OpenStack 2026.1 Core (ไม่แก้ไขระบบเดิม)<br/>ใช้เป็น Jump Host ได้หากไม่มี Floating IP ว่าง"]
    COMP["compute01 (192.168.1.7)<br/>OpenStack Compute เดิม (ไม่แก้ไขระบบเดิม)"]

    subgraph SWIFT["swift01 — Standalone SAIO VM (Layer 0: localnet1 192.168.1.0/24)"]
        OS["Ubuntu Server 24.04 LTS · 2 vCPU / 2 GB RAM / 10 GB Root Disk (t1.tiny)<br/>chrony NTP Sync · preserve_hostname: true"]
        API["Swift Proxy (:8080) + TempAuth<br/>Account / Container / Object Services (SAIO)"]
        VOL["Volume 20 GB (/dev/vdb) แบ่ง 4 Partitions (XFS)<br/>/srv/node/vdb1 · /srv/node/vdb2 · /srv/node/vdb3 · /srv/node/vdb4<br/>(replicas = 3 · mount_check = true)"]
        OS --- API --- VOL
    end

    USER -->|"SSH ตรง หรือ -J ผ่าน controller01"| SWIFT
    CTRL -.->|"อยู่ใน localnet1 เดียวกัน (แยกงานอิสระ)"| SWIFT
    CTRL <--> COMP
```

### ตารางข้อตกลงกลางที่ทุกคน (คนที่ 1, 2, 3) ต้องยึดตรงกัน

| หัวข้อ | ค่าที่กำหนดร่วมกัน | ผู้รับผิดชอบ & ผลกระทบต่อคนอื่น |
|---|---|---|
| **โหมดติดตั้ง & Auth** | **Swift All-in-One (SAIO)** + **TempAuth** (ไม่เชื่อม Keystone เดิม) | **ทุกคน:** รันแยกบน `swift01` เพื่อไม่กระทบ OpenStack Core เดิม |
| **สเปก VM `swift01`** | Ubuntu Server 24.04 LTS (`ubuntu-24.04-server`), Flavor **`t1.tiny` (2 vCPU, 2 GB RAM, Root Disk 10 GB)** | **คนที่ 1 / 2:** RAM 2 GB ต้องปรับจำนวน Worker ให้พอดี (พิจารณา Swapfile 1 GB บน Root Disk หากจำเป็น) |
| **การแบ่ง Storage** | **4 Partitions เท่านั้น** (`/dev/vdb1`–`/dev/vdb4` ก้อนละ ~5 GB จาก Volume 20 GB) | **คนที่ 1 / 2:** ไม่ใช้แบบ 1 Partition เพื่อรองรับ Ring แบบ 4 Devices |
| **Mount Points & Device Names** | **`/srv/node/vdb1`**, **`/srv/node/vdb2`**, **`/srv/node/vdb3`**, **`/srv/node/vdb4`** | **คนที่ 2:** ชื่อ Device ใน Swift Ring ต้องเป็น `vdb1`, `vdb2`, `vdb3`, `vdb4` ตรงทุกตัวอักษร |
| **Filesystem & `xattr`** | **XFS** พร้อมทดสอบ `setfattr` / `getfattr` ครบทั้ง 4 Mount Points | **คนที่ 1:** พิสูจน์ว่า Swift เขียน Object Metadata (`xattr`) ได้จริง |
| **สิทธิ์โฟลเดอร์ (`chown`)** | คนที่ 1 สร้าง Mount Point เป็น **`root:root` + `chattr +i`** แล้ว Mount ให้ครบ; **คนที่ 2** รัน `chown -R swift:swift /srv/node/vdb{1..4}` หลังสร้าง user `swift` | **คนที่ 2:** ต้องรัน **หลัง Mount เสร็จ** และรันครั้งเดียวก็พอ (สิทธิ์เก็บใน XFS ไม่หายหลัง Reboot) |
| **Swift Config สำคัญ** | **`replicas = 3`**, **`mount_check = true`**, `devices = /srv/node` | **คนที่ 2:** `mount_check = true` ช่วยกันไม่ให้ Swift เขียนลง Root Disk หาก Volume ไม่ได้ Mount |
| **ความจุใช้งานจริง** | เก็บได้ประมาณ **1/3 ของ 20 GB (~6.5 GB)** เพราะเก็บ 3 สำเนา (`replicas = 3`) | **คนที่ 3:** ใช้ไฟล์ขนาดเล็ก–กลางในการทดสอบ ไม่อัปโหลดไฟล์ใหญ่เกินจำเป็น |
| **Security Group & Port `8080`** | **ไม่เปิด `TCP 6200–6202` และ `TCP 873`**; เปิดเฉพาะ `TCP 22` (จำกัด CIDR) และเข้า `8080` ผ่าน SSH Tunnel (หรือเปิด `8080` เฉพาะ CIDR วง Lab) | **คนที่ 2:** `proxy-server.conf` ต้องตั้ง `bind_ip = 127.0.0.1` หรือ `0.0.0.0` เพื่อให้ SSH Tunnel (`127.0.0.1:8080`) ใช้งานได้ |
| **Time Sync (`chrony`)** | เปิด `chrony` และตรวจ `timedatectl` ให้ `synchronized: yes` | **คนที่ 1:** Swift ใช้ Timestamp ตัดสิน Replication และ Object Version |

---

## 2. Phase 0 — ยืนยันขอบเขตและข้อตกลงก่อนเริ่มงาน

ทำขั้นตอนนี้ **ก่อน** สร้าง VM หรือสั่ง Format Disk:

1. **ยืนยันกับอาจารย์ผู้สอน:**
   * ยืนยันว่าโครงงานเสริม **Swift All-in-One (SAIO) แบบ Standalone + TempAuth** นับเป็นคะแนน Bonus ได้
   * สอบถามเผื่อกรณี **Plan B (Loopback File):** หากโควตาหรือสิทธิ์บน OpenStack ของมหาวิทยาลัยไม่อนุญาตให้สร้าง Cinder Volume 20 GB สามารถใช้ Loopback Files 4 ไฟล์แทนได้หรือไม่
2. **ยืนยันข้อตกลงกับคนที่ 2 และคนที่ 3:**
   * ยืนยันชื่อ Device **`vdb1`–`vdb4`** ภายใต้ **`/srv/node/vdb1`–`/srv/node/vdb4`** และ `replicas = 3`
   * ยืนยันว่าคนที่ 2 จะเป็นคนรัน `sudo chown -R swift:swift /srv/node/vdb{1..4}` หลังสร้าง user `swift` และหลัง Volume Mount อยู่แล้ว
   * ยืนยันรูปแบบการเข้าใช้งาน Port `8080` (แนะนำ SSH Local Port Forwarding ที่ `127.0.0.1:8080`)

---

## 3. Phase 1 — สร้าง VM `swift01`, Network, Security Group, Hostname และ NTP

### 3.1 ตรวจสอบ Quota และสร้าง VM `swift01`

1. ตรวจสอบทรัพยากรคงเหลือบน OpenStack ชั้นนอก (Project `grp25` — **ตรวจแล้วผ่านเกณฑ์ใช้ Plan A ได้ ✅** ดูหลักฐาน [`01a-quota-overview.png`](evidence/01a-quota-overview.png)):
   * Instance: ใช้แล้ว `2/5` (เหลือ `3` — ต้องการ +1 ✅)
   * vCPU: ใช้แล้ว `8/16` (เหลือ `8` — ต้องการ +2 ✅)
   * RAM: ใช้แล้ว `20 GB / 24 GB` (เหลือ `4 GB` — ต้องการ +2 GB ✅)
   * Volume / Storage: Volumes `2/10` (เหลือ `8`), Volume Storage `80 GB / 200 GB` (เหลือ `120 GB` — ต้องการ +20 GB สำหรับ Root Disk และ +20 GB สำหรับ Data Volume ✅)
   * Security Groups: ใช้แล้ว `2/10` (เหลือ `8` ✅)
   * Floating IPs: Allocated `4/50` (เหลือ `46` — เพียงพอหากต้องการผูก FIP เพิ่มหรือใช้ Jump Host ผ่าน `controller01` ✅)
2. สร้าง Instance ชื่อ **`swift01`** (**สร้างสำเร็จแล้ว ✅** IP `192.168.1.180`, ดูหลักฐาน [`01b-swift01-instance.png`](evidence/01b-swift01-instance.png)):
   * **Image:** `ubuntu-24.04-server` (Ubuntu Server 24.04 LTS)
   * **Flavor:** `t1.tiny` (2 vCPU / 2 GB RAM / 10 GB Root Disk, `Create New Volume = No`)
   * **Network:** `localnet1` (`192.168.1.180`)
   * **Security Group:** `swift01-sg` (เฉพาะ `TCP 22`, `ICMP` จาก `192.168.1.0/24`)
   * **Key Pair:** `grp25_key` (เข้าผ่าน `controller01` Jump Host `<CONTROLLER_FLOATING_IP>`)

### 3.2 ตั้งค่า Security Group (`swift01-sg`)

| ทิศทาง | Protocol / Port | Source / Destination | เหตุผล |
|---|---|---|---|
| Inbound | `TCP 22` (SSH) | จำกัดเฉพาะ CIDR วง Lab / IP เครื่องผู้ดูแล | เข้าจัดการเครื่องและทำ SSH Tunnel |
| Inbound | `ICMP` | `192.168.1.0/24` (วง Lab) | ทดสอบความเชื่อมโยงระดับเครือข่าย |
| Inbound | `TCP 8080` (Proxy API) | **ไม่ต้องเปิด** หากใช้ SSH Tunnel (หรือเปิดเฉพาะ CIDR วง Lab หาก Client ยิงตรง) | ลดพื้นผิวการเข้าถึงจากภายนอก |
| Inbound | **`TCP 6200–6202`, `TCP 873`** | **ห้ามเปิด** | ใน SAIO ทุก Storage Server และ `rsync` คุยกันภายในเครื่องเดียวกัน |
| Outbound | `All` | `0.0.0.0/0` | ดาวน์โหลดแพ็กเกจ Swift, `chrony`, `xfsprogs`, `attr` |

### 3.3 ตั้ง Hostname ถาวร, NTP (`chrony`) และตรวจพื้นฐาน

SSH เข้า `swift01` แล้วรันคำสั่งต่อไปนี้:

```bash
# 1. ตั้ง Hostname และป้องกัน cloud-init รีเซ็ตกลับหลัง Reboot
sudo hostnamectl set-hostname swift01
echo "preserve_hostname: true" | sudo tee /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg
grep -qE "\bswift01\b" /etc/hosts || echo "127.0.1.1 swift01" | sudo tee -a /etc/hosts

# 2. อัปเดตแพ็กเกจและติดตั้ง chrony (NTP), xfsprogs (XFS), attr (ทดสอบ xattr)
sudo apt-get update
sudo apt-get install -y chrony xfsprogs attr
sudo systemctl enable --now chrony

# 3. ตรวจสอบสิทธิ์ sudo, เวลา, เน็ตเวิร์ก, RAM และพื้นที่ Root Disk
whoami && sudo -n true && echo "SUDO OK"
hostname
timedatectl
chronyc tracking
ip -br addr && ip route
free -h && df -h /
```

* **เกณฑ์ผ่านของ Phase 1:** `timedatectl` ต้องแสดง `System clock synchronized: yes`, `sudo -n true` ผ่านโดยไม่ติด Error และ `apt-get update` โหลดแพ็กเกจจากอินเทอร์เน็ตได้
* *(ตัวเลือกสำหรับ RAM 2 GB)* หากคนที่ 2 ต้องการ Swap กัน OOM ระหว่างลง Python/Swift packages ให้สร้างบน **Root Disk** เท่านั้น (ขนาด `1G` เพื่อให้เหลือพื้นที่บน Root Disk 10 GB เช่น `sudo fallocate -l 1G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile`) **ห้ามสร้างบน Volume ของ Swift**

### 3.4 Handover รอบที่ 1 (ปลดล็อกให้คนที่ 2 เตรียมแพ็กเกจได้ก่อน)

เมื่อ Phase 1 ผ่านแล้ว ให้ส่งข้อมูลชุดนี้ทางช่องทางส่วนตัวให้คนที่ 2 เพื่อเริ่มเตรียม/ติดตั้ง Dependencies ขนานกันได้เลย:
* Hostname: `swift01`
* IP และวิธี SSH (ตรง หรือ `-J` ผ่าน `controller01`)
* ยืนยันว่า `sudo`, `chrony`, `xfsprogs`, `attr` และ Internet Egress พร้อมแล้ว

---

## 4. Phase 2 — เตรียม Storage 4 Partitions (`vdb1`–`vdb4`), XFS, Auto-Mount และทดสอบ `xattr`/Reboot

### 4.1 แผนหลัก (Plan A): Cinder Volume 20 GB แบ่ง 4 Partitions

1. **ตรวจดิสก์ก่อน Attach (กันจำผิดลูกกับ Root Disk):**
   ```bash
   lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
   ```
2. สร้าง Cinder Volume ขนาด **20 GB** (เช่น `swift01-data-20g`) บน OpenStack ชั้นนอก และ **Attach เข้ากับ `swift01`**
3. **ตรวจก่อน Format ว่า `/dev/vdb` เป็นดิสก์ใหม่ ว่างเปล่า และไม่ใช่ Root Disk:**
   ```bash
   lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,SERIAL
   ```
   > [!CAUTION]
   > **ห้ามรันคำสั่งแบ่ง Partition หรือ `mkfs.xfs` เด็ดขาด** หากยังไม่ยืนยันจาก `lsblk` ว่า `/dev/vdb` มีขนาด `20G`, ช่อง `FSTYPE` ว่างเปล่า และไม่ถูก Mount อยู่ที่ `/` หรือ `/boot`

4. **แบ่ง 4 Partitions (`vdb1`–`vdb4`), Format XFS, ล็อกโฟลเดอร์ (`chattr +i`) และตั้ง `/etc/fstab`:**
   ```bash
   sudo parted -s -a optimal /dev/vdb mklabel gpt \
     mkpart primary xfs 0% 25% \
     mkpart primary xfs 25% 50% \
     mkpart primary xfs 50% 75% \
     mkpart primary xfs 75% 100%
   sudo partprobe /dev/vdb && sudo udevadm settle

   for i in 1 2 3 4; do
     DEV="/dev/vdb${i}"
     MP="/srv/node/vdb${i}"
     sudo mkfs.xfs -L "swift_vdb${i}" "${DEV}"
     sudo mkdir -p "${MP}"
     sudo chown root:root "${MP}" && sudo chmod 0755 "${MP}"
     sudo chattr +i "${MP}"
     UUID=$(sudo blkid -s UUID -o value "${DEV}")
     grep -q "${UUID}" /etc/fstab || \
       echo "UUID=${UUID}  ${MP}  xfs  noatime,nofail,x-systemd.device-timeout=10s  0  2" | sudo tee -a /etc/fstab
   done
   sudo systemctl daemon-reload
   sudo mount -a
   ```
   * **เหตุผลทางเทคนิค:**
     * `sudo chattr +i "${MP}"` ล็อกโฟลเดอร์เปล่าก่อน Mount เพื่อป้องกันไม่ให้ Swift เขียนไฟล์ลง Root Disk เงียบ ๆ หาก Volume หลุดในอนาคต (เมื่อ Mount ทับแล้ว ระบบจะเขียนลง Filesystem XFS ของ Partition ได้ตามปกติ)
     * `noatime` ครอบคลุม `nodiratime` อยู่แล้วจึงไม่ต้องใส่ซ้ำ
     * `nofail,x-systemd.device-timeout=10s` ป้องกัน VM ค้างหน้ารอ Disk ตอนบูต
     * `grep -q "${UUID}" /etc/fstab` ป้องกันบรรทัดซ้ำหากเผลอรันสคริปต์ซ้ำ

5. **ทดสอบ `xattr` จริงครบทั้ง 4 Partitions (`vdb1`–`vdb4`):**
   ```bash
   for i in 1 2 3 4; do
     f="/srv/node/vdb${i}/.xattr_test"
     sudo touch "$f" && sudo setfattr -n user.swift_test -v 1 "$f" && sudo getfattr -d "$f"
     sudo rm -f "$f"
   done
   ```
   * **เกณฑ์ผ่าน:** ทั้ง 4 ก้อนต้องแสดง `user.swift_test="1"` ครบทุกก้อน

6. **ทดสอบ Reboot Persistence จริง:**
   ```bash
   sudo reboot
   ```
   หลัง VM บูตกลับมาและ SSH เข้าได้ใหม่ ให้รันตรวจสอบทั้งหมดนี้:
   ```bash
   hostname && cat /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg
   timedatectl | grep -E "synchronized|NTP"
   lsblk -f
   df -h /srv/node/vdb1 /srv/node/vdb2 /srv/node/vdb3 /srv/node/vdb4
   mount | grep /srv/node
   ```
   * **เกณฑ์ผ่าน:** Hostname ยังเป็น `swift01`, `synchronized: yes` และ `/srv/node/vdb1`–`/srv/node/vdb4` ถูก Mount อัตโนมัติครบทั้ง 4 ก้อนด้วย XFS

---

### 4.2 แผนสำรอง (Plan B): Loopback Files 4 ไฟล์ (ใช้เมื่อสร้าง Cinder Volume ไม่ได้)

*(ใช้เฉพาะกรณี Quota หรือสิทธิ์ใน OpenStack ของมหาวิทยาลัยไม่อนุญาตให้สร้าง Cinder Volume และตกลงกับอาจารย์แล้ว)*

* ตรวจพื้นที่ว่างบน Root Disk ด้วย `df -h /` ก่อน (บน `t1.tiny` Root Disk 10 GB ให้สร้าง 4 ไฟล์ ก้อนละ **`1G`** รวม 4 GB เพื่อเหลือพื้นที่ให้ OS, Swift packages และ Logs)
* ใช้ชื่อโฟลเดอร์ **`/srv/node/vdb1`–`/srv/node/vdb4`** เหมือน Plan A เพื่อให้ Ring ของคนที่ 2 ไม่ต้องแก้ชื่อ Device

```bash
df -h /
sudo mkdir -p /srv /srv/node

for i in 1 2 3 4; do
  IMG="/srv/swift-disk-vdb${i}"
  MP="/srv/node/vdb${i}"
  sudo truncate -s 1G "${IMG}"
  sudo mkfs.xfs -L "swift_vdb${i}" "${IMG}"
  sudo mkdir -p "${MP}"
  sudo chown root:root "${MP}" && sudo chmod 0755 "${MP}"
  sudo chattr +i "${MP}"
  grep -q "${IMG}" /etc/fstab || \
    echo "${IMG}  ${MP}  xfs  loop,noatime,nofail  0  2" | sudo tee -a /etc/fstab
done
sudo systemctl daemon-reload
sudo mount -a
```

* จากนั้นรันลูปทดสอบ `setfattr` / `getfattr -d` ทั้ง 4 ก้อน และ `sudo reboot` เพื่อยืนยัน Auto-Mount เช่นเดียวกับ Plan A

---

## 5. จุดส่งต่องานและข้อควรระวังสำหรับคนที่ 2 และคนที่ 3 (Handover Guide)

### 5.1 ตารางบันทึกค่าส่งมอบจริง (ให้คนที่ 1 กรอกหลังทำ Phase 1–2 เสร็จ)

> [!NOTE]
> ห้ามใส่รหัสผ่าน, Token หรือ SSH Private Key ในตารางนี้ ให้ส่งข้อมูลล็อกอินผ่านแชทส่วนตัวของทีม

| รายการ | ค่าที่ตรวจสอบได้จริง (อัปเดตหลังติดตั้ง) | หมายเหตุ |
|---|---|---|
| Hostname / OS | `swift01` / Ubuntu Server 24.04 LTS | ตั้ง `preserve_hostname: true` แล้ว |
| สเปก VM | `t1.tiny`: `2 vCPU / 2 GB RAM / 10 GB Root Disk` | Ubuntu `24.04.3 LTS`; `/` ใช้ `21.5% of 8.65GB`, RAM ใช้งาน `11%`, ไม่มี Swapfile |
| Lab IP (`localnet1`) | `192.168.1.180` | เข้า SSH ผ่าน Jump Host `controller01` (รายละเอียดส่งทางส่วนตัว) |
| โหมด Storage ที่ใช้ | **Plan A: Cinder Volume 20 GB (`swift01-data-20g`)** | 4 Devices คงที่: `vdb1`–`vdb4` (Serial `2cbc212a-0a04-4329-a`) |
| Mount Points | `/srv/node/vdb1`, `/srv/node/vdb2`, `/srv/node/vdb3`, `/srv/node/vdb4` | เจ้าของเริ่มต้นเป็น `root:root` + `chattr +i` |
| UUIDs (`/etc/fstab`) | `vdb1: 08055c5a-ff6b-4c64-a77b-de35e5817f2c`<br>`vdb2: e38b8354-9587-4886-9419-55ec65b646fb`<br>`vdb3: 18397aef-6772-4aa3-8842-ad94f5c5dd2d`<br>`vdb4: ad31789e-cd05-4b4f-a682-827be2651485` | ใช้ `noatime,nofail,x-systemd.device-timeout=10s` |
| ผล `df -h` หลัง Reboot | **ก้อนละ `5.0G` (`Used 130M`, `Avail 4.9G`, `Use% 3%`)** ทั้ง 4 ก้อน | Auto-mount หลัง `sudo reboot` สำเร็จ (`xfs`, `attr2`, `noatime`) |
| ผล `xattr` (4 ก้อน) | **PASS** (`user.swift_test="1"` ครบทั้ง 4 ก้อน) | ทดสอบ `setfattr` + `getfattr -d` ครบ `/srv/node/vdb1`–`vdb4` |
| ผล `timedatectl` | `System clock synchronized: yes` (`NTP service: active`) | ใช้ `chrony` (ซิงค์กับ `ntp1.bknix.co.th`) |

---

### 5.2 สำหรับคนที่ 2 (Installation & Deployment) — สิ่งที่ต้องทำและข้อควรระวัง

1. **ต้องรันคำสั่ง `chown` หลัง Mount เสร็จ และหลังสร้าง user `swift` แล้ว (รันครั้งเดียว):**
   * ตอนนี้ Mount Points `/srv/node/vdb1`–`/srv/node/vdb4` ถูก Mount ทับไว้เรียบร้อยแล้ว แต่เจ้าของยังเป็น `root:root`
   * **หลังสร้าง user `swift` เสร็จ** ให้รันคำสั่งนี้ **1 ครั้ง** (ห้ามรันตอนยังไม่ได้ Mount):
     ```bash
     sudo chown -R swift:swift /srv/node/vdb{1..4}
     ls -ld /srv/node/vdb{1..4}
     ```
   * **ทำไมรันครั้งเดียวพอ:** สิทธิ์ `swift:swift` ถูกบันทึกลงใน Filesystem XFS ของแต่ละ Partition จึงไม่หายหลัง Reboot
   * **หากลืมรัน:** Swift Account/Container/Object Server จะเจอ **`Permission denied`** ทันทีเมื่อพยายามเขียนข้อมูลหรือสร้าง Ring directory
2. **ข้อควรระวังเรื่อง `chattr +i` บน Mount Point:**
   * ขณะที่ Volume ถูก **Mount อยู่** Swift และผู้ใช้สามารถอ่าน/เขียน/สร้างไฟล์ข้างใน `/srv/node/vdb1`–`vdb4` ได้ตามปกติ
   * แต่หากมีการ **Unmount** แล้วต้องการแก้ไข/ลบตัวโฟลเดอร์ `/srv/node/vdb*` เอง จะลบไม่ได้จนกว่าจะปลดล็อกด้วย `sudo chattr -i /srv/node/vdb{1..4}` ก่อน
3. **ข้อกำหนด Swift Ring และ Config ที่ต้องตรงกัน:**
   * `devices = /srv/node` และสร้าง Ring ครบ **4 Devices** ชื่อ **`vdb1`, `vdb2`, `vdb3`, `vdb4`** ตรงทุกตัวอักษร
   * ตั้งค่า **`replicas = 3`** และ **`mount_check = true`** ใน Account / Container / Object Server config
4. **ข้อกำหนด `bind_ip` ของ Proxy Server เพื่อให้ SSH Tunnel ใช้งานได้:**
   * ตั้ง `bind_ip = 127.0.0.1` หรือ `bind_ip = 0.0.0.0` (พอร์ต `8080`)
   * ห้ามตั้ง `bind_ip` เป็น IP อื่นที่ทำให้การ Forward มายัง `127.0.0.1:8080` บน `swift01` ล้มเหลว
5. **RAM 2 GB:** ควรลดจำนวน Workers ใน Swift configs (เช่น `workers = 1` หรือ `2`) และตรวจ `free -h` หลังเริ่ม Services

---

### 5.3 สำหรับคนที่ 3 (Testing, Administration & Documentation) — ข้อควรระวังตอนทดสอบ

1. **การเข้าถึง Swift Proxy API (`8080`) ผ่าน SSH Tunnel:**
   * กรณี SSH เข้า `swift01` ได้โดยตรง:
     ```bash
     ssh -i ~/.ssh/YOUR_KEY -N -L 8080:127.0.0.1:8080 ubuntu@<SWIFT01_SSH_IP>
     ```
   * กรณีไม่มี Floating IP บน `swift01` ต้องกระโดดผ่าน `controller01` (`-J` ProxyJump):
     ```bash
     ssh -i ~/.ssh/YOUR_KEY -J ubuntu@<CONTROLLER_SSH_IP> -N -L 8080:127.0.0.1:8080 ubuntu@<SWIFT01_PRIVATE_IP>
     ```
   * จากนั้นบนเครื่องทดสอบสามารถเรียก Endpoint ที่ `http://127.0.0.1:8080/auth/v1.0` (ตามค่าที่คนที่ 2 ส่งมอบ)
2. **ข้อจำกัดความจุจริง:**
   * แม้ Raw Volume จะมีขนาด **20 GB** แต่เนื่องจากตั้ง **`replicas = 3`** ความจุข้อมูลจริงที่เก็บได้จะอยู่ที่ประมาณ **1/3 (~6.5 GB)** (หรือ ~2.6 GB หากใช้ Plan B) ดังนั้นควรใช้ไฟล์ขนาดเล็ก–กลางในการทดสอบ Upload/Download/Checksum

---

## 6. แผนการเก็บหลักฐาน (Evidence) และสคริปต์วิดีโอส่วน Infrastructure (2–3 นาที)

### 6.1 รายการภาพหลักฐานของคนที่ 1 (แนะนำเก็บที่ `swift/evidence/`)

> [!WARNING]
> ก่อนอัปโหลดภาพขึ้น GitHub ให้ตรวจสอบและเบลอ/ตัดส่วนที่แสดง Password, Private Key, Token หรือข้อมูลลับทุกภาพ

1. **Quota & VM:**
   * ✅ [`01a-quota-overview.png`](evidence/01a-quota-overview.png) — หน้า Overview แสดง Quota คงเหลือของ Project `grp25` (Instances `2/5`, vCPUs `8/16`, RAM `20/24 GB`, Volumes `2/10`, Volume Storage `80/200 GB`, Floating IPs `4/50`, Security Groups `2/10`)
   * ✅ [`01b-swift01-instance.png`](evidence/01b-swift01-instance.png) — Instance `swift01` (`t1.tiny`, `ubuntu-24.04-server`, IP `192.168.1.180`, Key `grp25_key`, สถานะ `Active / Running`)
2. ✅ [`02-network-and-sg.png`](evidence/02-network-and-sg.png) — Security Group `swift01-sg` (`03b5954c-49d0-49c2-8c30-c83034c48da3`) เปิดเฉพาะ Ingress `TCP 22` (SSH) และ `ICMP` จากวง `192.168.1.0/24` (ไม่ได้เปิด `6200–6202`, `873` และ `8080`)
3. ✅ [`03-hostname-and-ntp.jpg`](evidence/03-hostname-and-ntp.jpg) — ผล `hostname` (`swift01`), `/etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg`, `/etc/hosts` (`127.0.1.1 swift01`), `chronyc tracking/sources` (`ntp1.bknix.co.th`) และ `timedatectl` (`System clock synchronized: yes`)
4. **Volume & `lsblk`:**
   * ✅ [`04a-lsblk-before-attach.jpg`](evidence/04a-lsblk-before-attach.jpg) — ผล `SUDO OK`, `ens3` (`192.168.1.180/24`) และ `lsblk` ก่อน Attach Volume (เห็นเฉพาะ `vda 10G`)
   * ✅ [`04b-volume-attached.png`](evidence/04b-volume-attached.png) — หน้า Volumes แสดง `swift01-data-20g` (`20GiB`, สถานะ `In-use`, `/dev/vdb on swift01`, `Bootable: No`)
   * ✅ [`04c-lsblk-after-mkfs.jpg`](evidence/04c-lsblk-after-mkfs.jpg) — ผล `mkfs.xfs` (`swift_vdb1`–`swift_vdb4`), UUID และ `lsblk -f` แสดง `vdb1`–`vdb4` Mount ที่ `/srv/node/vdb1`–`/srv/node/vdb4` (`4.8G` avail ต่อก้อน)
5. ✅ [`05-xattr-4-devices.png`](evidence/05-xattr-4-devices.png) — ผลลูปทดสอบ `setfattr` และ `getfattr -d` แสดง `user.swift_test="1"` ครบทั้ง `/srv/node/vdb1`–`/srv/node/vdb4`
6. ✅ [`06-fstab-and-after-reboot.jpg`](evidence/06-fstab-and-after-reboot.jpg) — เนื้อหา `/etc/fstab` (`UUID=... noatime,nofail,x-systemd.device-timeout=10s` ครบ 4 บรรทัด) + ผล `hostname` (`swift01`), `timedatectl` (`synchronized: yes`), `lsblk -f`, `df -h /srv/node/vdb*` (`5.0G` / `4.9G` avail ต่อก้อน) และ `mount | grep /srv/node` **หลัง `sudo reboot` จริง**

### 6.2 แนวทางอัดคลิปวิดีโอส่วน Infrastructure (ความยาว 2–3 นาที)

1. **0:00–0:35 (ภาพรวม & แยก VM):** อธิบายว่าสร้าง `swift01` (`2 vCPU / 2 GB / Ubuntu 24.04 LTS`) แยกจาก `controller01` และ `compute01` เพื่อไม่ให้กระทบระบบหลัก
2. **0:35–1:10 (Network, SG & NTP):** โชว์การตั้ง Security Group (จำกัด CIDR, ไม่เปิด `6200–6202`/`873` เพราะเป็น SAIO) + โชว์ `preserve_hostname` และ `timedatectl` (`synchronized: yes` สำหรับ Timestamp ของ Swift)
3. **1:10–2:10 (Storage 4 Partitions + XFS + `xattr` + `chattr +i`):** โชว์ Volume 20 GB ที่แบ่งเป็น `/dev/vdb1`–`/dev/vdb4` Format XFS, เหตุผลที่ล็อกโฟลเดอร์ด้วย `chattr +i` ก่อน Mount, `/etc/fstab` (`UUID`, `noatime`, `nofail`, `x-systemd.device-timeout=10s`) และผลทดสอบ `setfattr`/`getfattr` ครบ 4 ก้อน
4. **2:10–2:45 (ผลหลัง Reboot & ส่งไม้ต่อ):** โชว์ `lsblk -f`, `df -h`, `mount | grep /srv/node` หลัง Reboot จริง และอธิบายจุดส่งต่อให้คนที่ 2 รัน `chown -R swift:swift /srv/node/vdb{1..4}` หลังสร้าง user `swift` แล้วสร้าง Ring 4 devices (`vdb1`–`vdb4`)

---

## 7. Checklist ส่งมอบงานของคนที่ 1 (Definition of Done)

- [ ] **(ทำก่อนเริ่ม)** ยืนยันกับอาจารย์แล้วว่า SAIO + TempAuth นับเป็น Bonus (และแนวทาง Plan B หาก Volume ถูกจำกัดสิทธิ์)
- [ ] ตกลงชื่อ Mount Point (`/srv/node/vdb1`–`/srv/node/vdb4`), **4 ก้อน**, `replicas = 3`, `mount_check = true`, Proxy `bind_ip` และผู้ทำ `chown` กับคนที่ 2 เรียบร้อย
- [x] สร้าง `swift01` (`t1.tiny`: `2 vCPU / 2 GB RAM / 10 GB Root Disk`, Ubuntu 24.04 LTS, IP `192.168.1.180`), SG `swift01-sg` ปลอดภัย (จำกัด CIDR `192.168.1.0/24`, **ไม่เปิด `6200–6202`, `873`, `8080`**)
- [x] ตั้ง Hostname ถาวร (`hostnamectl` + `preserve_hostname: true` + `/etc/hosts`) และ `timedatectl` แสดง `System clock synchronized: yes` (ผ่าน `chrony`)
- [x] ยืนยัน `/dev/vdb` ว่าเป็นดิสก์ใหม่ก่อน Format, แบ่ง **4 Partitions** (`vdb1`–`vdb4`), Format เป็น **XFS**, ล็อกโฟลเดอร์ว่าง (`chattr +i`) และตั้ง `/etc/fstab` ด้วย `UUID` + `noatime,nofail,x-systemd.device-timeout=10s` (มี `grep -q` กันซ้ำ)
- [x] ทดสอบ `setfattr` / `getfattr -d` ครบทั้ง **4 ก้อน** และ **ทดสอบ `sudo reboot`** แล้ว Mount กลับมาครบอัตโนมัติ (`5.0G` / `4.9G` avail ต่อก้อน)
- [x] เตรียมเอกสาร Handover + คำสั่ง `sudo chown -R swift:swift /srv/node/vdb{1..4}` (รันหลัง Mount และหลังสร้าง user `swift`) สำหรับคนที่ 2 และแนวทาง SSH Tunnel + ขีดจำกัดความจุ ~1/3 สำหรับคนที่ 3
- [ ] เก็บภาพ Evidence ครบทุกขั้นตอนแล้ว (✅ 9 ไฟล์ใน `swift/evidence/` — ตรวจไม่ให้มี Secret หลุดก่อน Push) และรอสแตนด์บายอัดคลิปส่วน Infrastructure 2–3 นาทีส่งให้คนที่ 3 ตัดต่อรวม
