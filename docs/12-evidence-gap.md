# เช็กลิสต์ตรวจสอบหลักฐานที่ขาด (Evidence Gap Checklist)

เอกสารนี้เปรียบเทียบ "สิ่งที่รายงาน (`docs/10-final-report-draft.md`) ต้องใช้" กับไฟล์ที่มีอยู่จริงใน `evidence/` (37 ไฟล์) และ `swift/evidence/` (10 ไฟล์) รวมถึงจุดตรวจพิเศษในส่วน **2.4 Storage**, เลข **TC ที่หลักฐานยังไม่ตรงขั้นตอนย่อย**, **ภาพ error Nova timeout 186 วินาที**, และ**ความเสี่ยงด้านความปลอดภัยก่อนส่ง**

---

## 1. ตารางตรวจสอบหลักฐานทั้งหมด

| หัวข้อ / รายการที่รายงานต้องใช้ | ภาพ / หลักฐานที่ควรมี | มีแล้วหรือยัง | ชื่อไฟล์ที่มีจริง หรือชื่อไฟล์ที่ควรตั้ง |
| :--- | :--- | :--- | :--- |
| **Deployment & Services** (`TC-01`–`TC-16`) | ภาพ Prechecks, Deploy, Containers, Nova/Neutron agents, Horizon API Access/Hypervisors/Images/Flavors/Topology, CLI `vxlan`/`mtu 1400`, No-Volume/Unpause check, `project-a` RBAC/Quota, `cs223-net-2` SSH ข้ามวง, `ext-net` + `br-ex` NAT + `ping 8.8.8.8` | **มีแล้วครบ (16/16)** | ดูรายชื่อไฟล์จริงใน `evidence/01-deployment/` ถึง `evidence/05-admin/` (37 ไฟล์) |
| **TC-02:** ตรวจสอบ OpenStack CLI & API Access | 1) ผล CLI ดูบริการ/ทรัพยากร<br>2) หน้า Horizon `Project → API Access` | **มีแล้วครบ** | `evidence/02-services/07-cli-services-resources.png`, `evidence/04-horizon/12-horizon-api-access.png` |
| **TC-07:** Private Network VXLAN & MTU 1400 | ผล CLI `openstack network show cs223-private-net` และ `openstack subnet show cs223-private-subnet` แสดง `provider:network_type = vxlan` และ `mtu = 1400` คู่กัน | **มีแล้วครบ** | `evidence/04-horizon/07-horizon-networks-ext.png`, `evidence/03-vm-validation/03-cirros-network.png`, `evidence/02-services/08-cli-private-network-vxlan-mtu.png` |
| **TC-11:** สร้าง VM `cs223-test-vm` (`Create New Volume = No`) | หลักฐานยืนยันว่า VM ไม่ได้ผูก Volume ตอนสร้าง (`volumes_attached` ว่าง) | **มีแล้วครบ** | `evidence/03-vm-validation/01-instance-active.png`, `evidence/04-horizon/01-horizon-dashboard.png`, `evidence/03-vm-validation/10-instance-no-volume-check.png` |
| **TC-13:** วงจรชีวิต VM (Pause / Unpause) | ภาพสถานะ `Paused` และภาพยืนยันการกลับมา `ACTIVE` / `Running` | **มีแล้วครบ** | `evidence/03-vm-validation/05-instance-paused.png`, `evidence/04-horizon/11-horizon-instances-multi.png`, `evidence/03-vm-validation/11-instance-unpaused-active.png` |
| **Swift 2.1–2.3:** Quota `grp25`, `swift01-sg`, VM `swift01`, Hostname + `chrony` | ภาพ Horizon Quota, Network/SG, `swift01` Active, และผล `preserve_hostname` + `chrony` | **มีแล้วครบ (เบลอแล้ว)** | `swift/evidence/01a-quota-overview.png`, `01b-swift01-instance.png`, `02-network-and-sg.png`, `03-hostname-and-ntp.jpg` |
| **Swift 2.4 (ก):** `lsblk` ก่อน attach & เห็น `vdb` | ผล `lsblk` แสดง `vda` และ `vdb` 20G ก่อนแบ่งพาร์ติชัน | **มีแล้ว** | `swift/evidence/04a-lsblk-before-attach.jpg` |
| **Swift 2.4 (ข):** Volume attached บน Horizon | หน้า Horizon `Volumes` แสดง `swift01-data-20g` (`20GiB`, `In-use`, `/dev/vdb on swift01`, `Bootable: No`) | **มีแล้ว** | `swift/evidence/04b-volume-attached.png` |
| **Swift 2.4 (ค):** `lsblk -f` หลัง format XFS 4 partitions | ผล `mkfs.xfs` + `lsblk -f` แสดง `vdb1`–`vdb4` (`swift_vdb1`–`4`) พร้อม UUID | **มีแล้ว** | `swift/evidence/04c-lsblk-after-mkfs.jpg` |
| **Swift 2.4 (ง):** ทดสอบ `xattr` 4 อุปกรณ์ | ผล `setfattr` / `getfattr` แสดง `user.swift_test="1"` บน `vdb1`–`vdb4` | **มีแล้ว** | `swift/evidence/05-xattr-4-devices.png` |
| **Swift 2.4 (จ):** `/etc/fstab` และผลหลัง reboot | คำสั่ง `sudo reboot`, กลับเข้าเครื่องตรวจ `grep fstab`, `lsblk -f`, `df -h`, `mount` ครบทั้ง 4 อุปกรณ์ | **มีแล้ว (เบลอแล้ว)** | `swift/evidence/06-fstab-and-after-reboot.jpg` |
| **Swift 2.4 (เสริมหลังส่งต่อ):** สิทธิ์ `swift:swift` บน `/srv/node/vdb1..4` | ภาพคำสั่ง `ls -ld /srv/node/vdb1 /srv/node/vdb2 /srv/node/vdb3 /srv/node/vdb4` หลังคนที่ 2 ตั้งสิทธิ์เสร็จ | **ยังไม่มีภาพ** (มีแค่คำอธิบายใน `swift/02-deployment-and-handover.md`) | ควรตั้งชื่อเพิ่ม: `swift/evidence/07-srv-node-ownership.png` |
| **อุปสรรค (ข้อ 4.2):** Error Nova Timeout 186 วินาที (Cinder ค้าง `downloading`) | ภาพหน้า Error จาก Horizon/Log หรือรายการ Volume `74477da1-...` ที่เคยค้าง | **ยังไม่มีใน Repo** | ควรตั้งชื่อเพิ่ม: `swift/evidence/00-nova-volume-timeout-186s.png` |
| **อุปสรรคทีม (ข้อ 4.3):** ปัญหา MariaDB `3306` / ProxySQL (`docs/09`) | ภาพ Error Log และผลแก้ปัญหาจากสมาชิกคนที่ 1–2 | **ยังไม่มีใน Repo** `[TODO-ทีม]` | ควรตั้งชื่อเพิ่ม: `evidence/01-deployment/04-mariadb-proxysql-fix.png` |
| **Swift คนที่ 3 (ถ้ามี):** ผลทดสอบผู้ใช้ Swift / คู่มือการใช้งาน | เอกสารและภาพผลทดสอบ `swift stat` / อัปโหลด-ดาวน์โหลดผ่าน CLI ของคนที่ 3 | **ยังไม่มีใน Repo** `[TODO-ทีม]` | ควรตั้งชื่อเพิ่ม: `swift/03-testing-and-user-guide.md` และ `swift/evidence/08-swift-user-tests.png` |

---

## 2. ขั้นตอนเก็บหลักฐานที่ขาด (Read-Only เท่านั้น) และข้อมูลที่ต้องปิดบัง

> [!CAUTION]
> ทุกขั้นตอนด้านล่างใช้คำสั่ง **อ่านอย่างเดียว (Read-Only)** เพื่อไม่ให้กระทบระบบที่ติดตั้งสำเร็จแล้ว และห้ามสร้าง/ลบ Volume หรือ VM ใหม่เพื่อจำลอง Error ซ้ำ

### 2.1 สำหรับ `TC-02`: `evidence/04-horizon/12-horizon-api-access.png`
- **วิธีเก็บ (Read-Only):** เปิด Horizon → เข้าเมนู `Project → API Access` → แคปหน้าจอตาราง Service Endpoints
- **สิ่งที่ต้องเบลอ/ปิดบัง:** URL ของ OpenStack Horizon ที่ติด `<CONTROLLER_FLOATING_IP>` (`172.31.x.x`) ในแถบ Address Bar และชื่อบัญชีมุมขวาบน (หากไม่ต้องการเปิดเผย)

### 2.2 สำหรับ `TC-07`: `evidence/02-services/08-cli-private-network-vxlan-mtu.png`
- **วิธีเก็บ (Read-Only):** บน `controller01` (หลัง source RC file) รันคำสั่ง:
  ```bash
  openstack network show cs223-private-net -c name -c provider:network_type -c mtu -c status
  openstack subnet show cs223-private-subnet -c name -c cidr -c gateway_ip -c enable_dhcp
  ```
- **สิ่งที่ต้องเบลอ/ปิดบัง:** Prompt หรือข้อความบน terminal ที่อาจติด `<CONTROLLER_FLOATING_IP>` (`172.31.x.x`), รหัสผ่าน หรือ Token

### 2.3 สำหรับ `TC-11`: `evidence/03-vm-validation/10-instance-no-volume-check.png`
- **วิธีเก็บ (Read-Only):** บน `controller01` รันคำสั่ง:
  ```bash
  openstack server show cs223-test-vm -c name -c status -c flavor -c image -c volumes_attached
  ```
  *(ผล `volumes_attached` ต้องว่าง `[]` เพื่อยืนยันว่าไม่ได้บูตจาก Cinder Volume)*
- **สิ่งที่ต้องเบลอ/ปิดบัง:** แถบหัวเทอร์มินัลหรือคำสั่ง SSH ก่อนหน้าหากแสดง `172.31.x.x`

### 2.4 สำหรับ `TC-13` (เสริม): `evidence/03-vm-validation/11-instance-unpaused-active.png`
- **วิธีเก็บ (Read-Only):** สามารถใช้อ้างอิงภาพ `evidence/04-horizon/11-horizon-instances-multi.png` ที่มีอยู่แล้ว (แสดง `cs223-test-vm` สถานะ `Active`) หรือรัน `openstack server show cs223-test-vm -c name -c status -c OS-EXT-STS:vm_state` โดยไม่ต้อง Pause/Unpause ใหม่
- **สิ่งที่ต้องเบลอ/ปิดบัง:** `172.31.x.x` ใน terminal หากปรากฏ

### 2.5 สำหรับอุปสรรค Nova Timeout 186 วินาที: `swift/evidence/00-nova-volume-timeout-186s.png`
- **วิธีเก็บ (Read-Only — ห้ามสร้าง error ซ้ำ):**
  1. ตรวจดูภาพเดิมที่เคยแคปไว้ตอนเกิดปัญหา (เช่น ภาพ Error/Instance Fault หรือ Volume `74477da1-...` ที่อัปโหลดระหว่างทำงาน) หากมีไฟล์ภาพต้นฉบับในเครื่องให้เบลอแล้วนำมาบันทึก
  2. หากไม่มีภาพเดิม ให้ดึงประวัติ Read-Only จาก log บน `controller01` (ถ้า log ยังเก็บอยู่):
     ```bash
     sudo grep -i "74477da1\|186\|BlockDeviceMapping" /var/log/kolla/nova/nova-compute.log /var/log/kolla/nova/nova-conductor.log | tail -n 30
     ```
- **สิ่งที่ต้องเบลอ/ปิดบัง:** `172.31.x.x`, Credential/Token ใน log, URL ภายใน Horizon และชื่อบัญชีมุมขวาบน

### 2.6 สำหรับสิทธิ์ `swift:swift` บนอุปกรณ์เก็บข้อมูล: `swift/evidence/07-srv-node-ownership.png`
- **วิธีเก็บ (Read-Only):** บน `swift01` รันคำสั่ง:
  ```bash
  ls -ld /srv/node/vdb1 /srv/node/vdb2 /srv/node/vdb3 /srv/node/vdb4
  ```
- **สิ่งที่ต้องเบลอ/ปิดบัง:** บรรทัด SSH ProxyCommand หรือ IP `172.31.x.x` ที่อยู่เหนือ prompt

---

## 3. แจ้งเตือนความปลอดภัยในไฟล์ทีมที่พบระหว่างตรวจสอบ

> [!WARNING]
> **ตรวจพบ IP ภายนอก (`172.31.x.x`) หลุดอยู่ในไฟล์ของเพื่อนร่วมทีม:**
> - ในไฟล์ `swift/02-deployment-and-handover.md` บรรทัดที่ 50 มี IP วง `172.31.x.x` ของ `controller01` ปรากฏอยู่ในตัวอย่างคำสั่ง `ProxyCommand`
> - **คำแนะนำ:** ควรแจ้ง `Phurin` ให้แก้ไขบรรทัดดังกล่าวเป็น `<CONTROLLER_FLOATING_IP>` ก่อนส่งรายงานหรือเปิดเผย Git repository นี้ (Pooh ไม่ควรแก้ทับไฟล์ของเพื่อนโดยไม่แจ้งก่อน)
