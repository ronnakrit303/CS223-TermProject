# สคริปต์วิดีโอสาธิต (Demo Script) — ส่วนงานของ Pooh

> [!IMPORTANT]
> **ข้อกำหนดการบันทึกวิดีโอ (ความปลอดภัยและคำสั่งแบบอ่านอย่างเดียว):**
> 1. ใช้เฉพาะคำสั่ง **Read-Only** (อ่าน/ตรวจสอบสถานะเท่านั้น) **ห้าม**รันคำสั่งที่เปลี่ยนแปลงหรือทำลายข้อมูลระหว่างอัดเดโม (เช่น คำสั่งแบ่งพาร์ติชัน, ฟอร์แมตดิสก์, ลบไฟล์แบบบังคับ, เปลี่ยนสิทธิ์เจ้าของ, หรือรีบูตเครื่อง)
> 2. เชื่อมต่อ SSH ไปยัง `controller01` และ `swift01` **ให้เรียบร้อยก่อนเริ่มอัด** เพื่อไม่ให้ติด `<CONTROLLER_FLOATING_IP>`, path ของ Private Key, หรือรหัสผ่านบนหน้าจอ
> 3. หากเปิดหน้า OpenStack Horizon ให้ซ่อน/เบลอแถบ URL และชื่อบัญชีมุมขวาบนก่อนเผยแพร่วิดีโอ

---

## การเตรียมตัวก่อนเริ่มบันทึก (Pre-Recording Read-Only Check)

- เปิดเบราว์เซอร์ OpenStack Horizon ค้างไว้ 2 แท็บหลัก (แท็บระบบ 2-Node/โปรเจกต์ `project-a` และแท็บโปรเจกต์ `grp25` สำหรับ `swift01`)
- เปิดเทอร์มินัล 2 หน้าต่าง:
  - หน้าต่างที่ 1: ล็อกอินบน `controller01` พร้อมโหลดไฟล์ OpenStack RC (`source <OPENSTACK_RC_FILE>`)
  - หน้าต่างที่ 2: ล็อกอินบน `swift01` เรียบร้อยแล้ว (`ubuntu@swift01:~$`)

---

## ช่วง A: รอบที่ 1 — Testing, Administration & Multi-Network (ประมาณ 2:30 นาที)

| เวลา | เปิดหน้าไหน หรือสั่งคำสั่งอะไร | บทพูด (ภาษาไทย 1–2 ประโยค) | สิ่งที่ต้องเห็นบนจอ |
| :--- | :--- | :--- | :--- |
| **0:00–0:25** | **Horizon:** `Admin → Compute → Hypervisors` และ `Admin → System → Network Agents`<br>**CLI บน `controller01`:**<br>`openstack compute service list`<br>`openstack network agent list` | สวัสดีครับ ส่วนแรกเป็นการตรวจสอบความพร้อมของคลัสเตอร์ OpenStack 2-Node หลังติดตั้งเสร็จ จะเห็นโหนด `controller01` และ `compute01` พร้อมบริการ Nova และ Neutron ทำงานครบทั้ง 2 โหนดครับ | ตาราง Hypervisors แสดง `controller01` กับ `compute01`, บริการ Nova สถานะ `up`, และ Neutron agents สถานะ `:-)` |
| **0:25–0:55** | **Horizon:** `Identity → Projects` (ดู `project-a` Quotas และ Members)<br>**CLI บน `controller01`:**<br>`openstack role assignment list --names`<br>`openstack quota show project-a` | ต่อมาเป็นงานด้าน Administration ตามโมเดล RBAC คือการสร้างโปรเจกต์ `project-a` มอบสิทธิ์บทบาท `member` ให้ผู้ใช้ `a-user` และกำหนดขีดจำกัด Quota เพื่อควบคุมการใช้ทรัพยากรครับ | หน้า Horizon แสดง `a-user` ใน `project-a` บทบาท `member` และผล CLI แสดงค่า Quota ของ `project-a` |
| **0:55–1:25** | **Horizon:** `Project → Network → Network Topology` และ `Project → Compute → Instances`<br>**CLI บน `controller01`:**<br>`openstack router show cs223-router`<br>`openstack server list` | ในด้านเครือข่ายเสมือน เราสร้างเครือข่าย VXLAN 2 วงคือ `10.10.0.0/24` และ `10.20.0.0/24` เชื่อมเข้า `cs223-router` เดียวกัน เพื่อให้ VM `cs223-test-vm` และ `cs223-vm-2` สื่อสารข้ามวงได้ครับ | ผัง Network Topology แสดง Router เชื่อม 2 เครือข่ายภายใน + `ext-net` และ VM ทั้งสองสถานะ `ACTIVE` |
| **1:25–2:00** | **Horizon:** `Project → Network → Floating IPs`<br>**CLI บน `controller01`:**<br>`openstack floating ip list`<br>`ip -br addr show br-ex`<br>`sudo iptables -t nat -L POSTROUTING -n -v` | สำหรับการออกภายนอก เราใช้ `ext-net` จอง Floating IP `172.24.4.122` ให้ `cs223-test-vm` และตั้ง IP Gateway `172.24.4.1/24` บน `br-ex` คู่กับ NAT MASQUERADE บน `ens3` เพื่อแก้ปัญหา `Destination Host Unreachable` ครับ | ตาราง Floating IP `172.24.4.122`, IP ของ `br-ex`, และกฎ `MASQUERADE` บนอินเทอร์เฟซ `ens3` |
| **2:00–2:30** | **Terminal (SSH เข้า `cs223-test-vm`):**<br>`ip addr`<br>`ping -c 4 8.8.8.8`<br>*(หรือ ping ไปยัง IP ของ `cs223-vm-2` ในวง `10.20.0.x`)* | เมื่อทดสอบจากภายใน VM จะเห็น MTU `1400` สำหรับ VXLAN และสามารถ `ping 8.8.8.8` ออกอินเทอร์เน็ตได้ครบ 4 แพ็กเกตโดยไม่สูญหายครับ | ผล `ping -c 4 8.8.8.8` แสดง `4 transmitted, 4 received, 0% packet loss` และ IP วง `10.10.0.x` |

---

## ช่วง B: รอบที่ 2 — Bonus OpenStack Swift Infrastructure & Storage (ประมาณ 2:45 นาที)

| เวลา | เปิดหน้าไหน หรือสั่งคำสั่งอะไร | บทพูด (ภาษาไทย 1–2 ประโยค) | สิ่งที่ต้องเห็นบนจอ |
| :--- | :--- | :--- | :--- |
| **0:00–0:30** | **Horizon (โปรเจกต์ `grp25`):**<br>`Project → Compute → Overview` (ดู Quota)<br>`Project → Network → Security Groups` (ดู `swift01-sg`)<br>`Project → Compute → Instances` (ดู `swift01`) | ในส่วน Bonus OpenStack Swift (SAIO) ผมรับผิดชอบงาน Infrastructure และ Storage บนโปรเจกต์ `grp25` โดยตรวจสอบ Quota และตั้ง `swift01-sg` เปิดเฉพาะ SSH และ ICMP จากวง `192.168.1.0/24` ครับ | Quota `grp25`, กฎ Ingress `TCP 22` / `ICMP` จาก `192.168.1.0/24` (ปิดพอร์ต `6200–6202`, `873`, `8080`), และ VM `swift01` (`192.168.1.180`) |
| **0:30–1:00** | **Horizon:** `Project → Volumes → Volumes`<br>*(ชี้ที่ `swift01-data-20g`)* | ระหว่างสร้าง VM เคยพบปัญหา Nova timeout 186 วินาทีจาก Cinder ค้าง `downloading` จึงแก้โดยสร้าง VM แบบไม่สร้าง Boot Volume แล้วสร้าง Data Volume `swift01-data-20g` ขนาด 20 GiB มาแนบที่ `/dev/vdb` ภายหลังครับ | รายการ Volume `swift01-data-20g` ขนาด `20GiB`, `Status: In-use`, `Bootable: No`, `Attached To: /dev/vdb on swift01` |
| **1:00–1:30** | **CLI บน `swift01`:**<br>`hostname`<br>`cat /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg`<br>`timedatectl \| grep -E "synchronized\|NTP"` | ภายในเครื่อง `swift01` ตั้งค่า `preserve_hostname: true` เพื่อไม่ให้ชื่อเครื่องเปลี่ยนหลังรีบูต และตรวจสอบ `chrony` ให้ซิงก์เวลากับเซิร์ฟเวอร์ NTP เรียบร้อยครับ | `swift01`, `preserve_hostname: true`, `System clock synchronized: yes`, `NTP service: active` |
| **1:30–2:15** | **CLI บน `swift01`:**<br>`lsblk -f`<br>`grep "/srv/node/vdb" /etc/fstab`<br>`lsattr -d /srv/node/vdb1 /srv/node/vdb2 /srv/node/vdb3 /srv/node/vdb4` | จากนั้นนำ `/dev/vdb` มาแบ่งเป็น 4 พาร์ติชัน XFS ตั้งป้าย `swift_vdb1` ถึง `swift_vdb4` ล็อกโฟลเดอร์จุด mount ด้วย `chattr +i` และตั้งค่า mount อัตโนมัติด้วย UUID ใน `/etc/fstab` พร้อม `nofail` ครับ | `vdb1`–`vdb4` เป็น `xfs` มี UUID ตรงกับ `/etc/fstab` และผล `lsattr` แสดงแฟล็ก `i` ป้องกันการเขียนทับจุด mount |
| **2:15–2:45** | **CLI บน `swift01`:**<br>`df -h /srv/node/vdb1 /srv/node/vdb2 /srv/node/vdb3 /srv/node/vdb4`<br>`mount \| grep /srv/node`<br>`ls -ld /srv/node/vdb1 /srv/node/vdb2 /srv/node/vdb3 /srv/node/vdb4`<br>`curl -s http://127.0.0.1:8080/healthcheck` | หลังทดสอบรีบูตเครื่อง พาร์ติชันทั้ง 4 ยังคง mount ครบพาร์ติชันละ `5.0G` พร้อมออปชัน XFS `attr2` สำหรับ `xattr` เพื่อส่งต่อให้ทีมติดตั้ง Swift SAIO จนผ่าน `healthcheck OK` พร้อมใช้งานครับ | พื้นที่ `/srv/node/vdb1`–`vdb4` (`5.0G`, `Used 130M`), `mount` แสดง `attr2`, สิทธิ์ `swift:swift`, และผล `OK` จาก `127.0.0.1:8080/healthcheck` |
