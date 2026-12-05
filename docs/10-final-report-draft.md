# ร่างรายงานโครงงาน CS223 (ฉบับเตรียมเรียบเรียงเป็น PDF)

> [!IMPORTANT]
> **คำแนะนำการจัดทำฉบับส่ง (PDF & นโยบาย AI ของวิชา):**
> 1. **รูปแบบไฟล์:** ส่งออกเป็นไฟล์ **PDF** โดยใช้ฟอนต์ **TH Sarabun** (เช่น `TH Sarabun New` หรือ `TH SarabunPSK`) ทั้งเล่มตามข้อกำหนดรายวิชา
> 2. **การเรียบเรียง:** เอกสารนี้เป็นร่างโครงสร้างและข้อเท็จจริงจากหลักฐานใน repository เพื่อให้ **Pooh** นำไปเรียบเรียงใหม่ด้วยภาษาของตนเองก่อนส่ง
> 3. **ความปลอดภัย:** ห้ามใส่รหัสผ่าน, Private Key, Token หรือ IP ภายนอก (`172.31.x.x`) ลงในรายงานและภาพประกอบ (ในเอกสารนี้ใช้ `<CONTROLLER_FLOATING_IP>` แทน)

---

## ข้อมูลหัวรายงาน (หน้าปก / ส่วนต้นรายงาน)

- **Assignment:** หัวข้อที่ 4 — ติดตั้ง และ Admin ระบบ OpenStack 2 [Implementation] *(อ้างอิง `docs/09-final-report-draft-and-demo-script.md` — โปรดตรวจเลขและชื่อหัวข้อทางการอีกครั้ง `[TODO-ทีม]`)*
- **ชื่อโครงงาน:** การติดตั้งและบริหารจัดการระบบ OpenStack 2026.1 แบบ Multi-Node (2 Nodes) ด้วย Kolla Ansible พร้อมส่วนเสริม OpenStack Swift (SAIO)
- **Demo Video:** `[TODO]` *(แทรกลิงก์วิดีโอสาธิตหลังบันทึกตาม `docs/11-demo-script.md` เสร็จ)*
- **รายชื่อผู้จัดทำ (Students):**
  - `[TODO-ทีม]` **Pooh** — ชื่อ-นามสกุลจริง และรหัสนักศึกษา (รอบที่ 1: สมาชิกคนที่ 3 Testing / Administration / Documentation | รอบที่ 2 Swift: สมาชิกคนที่ 1 Infrastructure & Storage)
  - `[TODO-ทีม]` สมาชิกคนที่ 1 (รอบที่ 1: `ronnakrit303` / `[TODO-ทีม]` ระบุชื่อ-รหัสนักศึกษา และยืนยันหน้าที่หลัก)
  - `[TODO-ทีม]` สมาชิกคนที่ 2 (รอบที่ 1 / รอบที่ 2: `Phurin` / `[TODO-ทีม]` ระบุชื่อ-รหัสนักศึกษา และหน้าที่แต่ละรอบ)
  - `[TODO-ทีม]` สมาชิกคนที่ 3 ของรอบที่ 2 Swift (ระบุชื่อ-รหัสนักศึกษา หากแยกบทบาท)

---

## 1. แนะนำหัวข้อและประโยชน์ (Introduction & Benefits)

### 1.1 ภาพรวมหัวข้อโครงงาน
โครงงานนี้จัดทำระบบ Private Cloud IaaS โดยใช้ **OpenStack 2026.1** ติดตั้งแบบ Multi-Node จำนวน 2 โหนด (`controller01` และ `compute01`) ผ่านเครื่องมือ **Kolla Ansible** (แพ็กเกจ Kolla 22.2.1.dev36, Ansible 2.19.15) บนระบบปฏิบัติการ **Ubuntu 24.04.3 LTS** (อ้างอิง `README.md`, `docs/01-project-overview.md`) จากนั้นต่อยอดส่วนเสริม **OpenStack Swift** แบบ Standalone All-in-One (**SAIO**) บน VM ชื่อ `swift01` เพื่อสาธิตการจัดเก็บข้อมูลแบบ Object Storage แยกจากคลัสเตอร์หลัก (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`, `swift/02-deployment-and-handover.md`)

### 1.2 วัตถุประสงค์และประโยชน์ที่ได้รับ
- **จำลองสถาปัตยกรรมแยกหน้าที่ (Control vs Compute):** แยกบริการควบคุม (`controller01`) ออกจากโหนดประมวลผล VM (`compute01`) เพื่อให้ระบบใกล้เคียงการใช้งานจริง (อ้างอิง `docs/01-project-overview.md`, `docs/02-architecture.md`)
- **บริหารจัดการทรัพยากรและสิทธิ์อย่างเป็นระบบ:** กำหนดบทบาทผู้ใช้ด้วยโมเดล RBAC `(User, Role, Scope)` และควบคุมการใช้ทรัพยากรด้วย Quota (อ้างอิง `docs/09-final-report-draft-and-demo-script.md`, `evidence/05-admin/`)
- **จำลองเครือข่ายเสมือนและออกอินเทอร์เน็ตได้จริง:** สร้างเครือข่าย VXLAN หลายวงเชื่อมต่อผ่าน Virtual Router (`cs223-router`) และใช้งาน Floating IP ผ่าน `ext-net` เพื่อออกอินเทอร์เน็ตได้จริง (อ้างอิง `docs/01-project-overview.md`, `evidence/03-vm-validation/08-vm-ping-internet.png`)
- **ต่อยอดทักษะ Storage Infrastructure:** ฝึกเตรียมพื้นที่ดิสก์เสมือนระดับ block storage มาแบ่งพาร์ติชัน XFS สำหรับ Object Storage ที่รองรับ extended attributes (`xattr`) และ mount อัตโนมัติหลังรีบูต (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`)

---

## 2. สถาปัตยกรรมระบบ (System Architecture)

โครงงานแบ่งสถาปัตยกรรมเป็น 2 ระบบบนเครือข่าย `localnet1` (`192.168.1.0/24`, MTU `1450`) ได้แก่ ระบบหลัก OpenStack 2-Node และระบบเสริม OpenStack Swift (SAIO)

### 2.1 (ก) สถาปัตยกรรม OpenStack 2-Node และเครือข่ายเสมือน
- **Layer 0 (Host Infrastructure):** โหนด `controller01` (`192.168.1.160`) และ `compute01` (`192.168.1.7`) มีสเปกโหนดละ 4 vCPU, RAM ประมาณ 9.7 GiB, Root Disk 30 GB และ `/var/lib/docker` 40 GB (อ้างอิง `docs/02-architecture.md`)
- **Layer 1 (OpenStack 2026.1 Services):** รันใน Docker containers โดย `controller01` ทำหน้าที่ควบคุมหลัก (Keystone, Glance, Placement, Nova Control, Neutron Server, Cinder, Horizon, MariaDB/RabbitMQ) และ `compute01` รันบริการประมวลผล (`nova_compute`, `nova_libvirt`, `neutron_openvswitch_agent`) ทั้งนี้มีการหยุดบริการ `haproxy` และ `proxysql` เพื่อประหยัดทรัพยากร (อ้างอิง `docs/02-architecture.md`, `docs/09-final-report-draft-and-demo-script.md`)
- **Layer 2 (Tenant Networks & Guest VMs):** มีเครือข่ายภายใน VXLAN MTU `1400` จำนวน 2 วง (`cs223-private-net` `10.10.0.0/24` และ `cs223-net-2` `10.20.0.0/24`) เชื่อมผ่าน `cs223-router` ออกไปยัง `ext-net` (`172.24.4.0/24`) และใช้ `br-ex` (`172.24.4.1/24`) ร่วมกับ `iptables` MASQUERADE บน `ens3` ของ `controller01` (อ้างอิง `README.md`, `docs/01-project-overview.md`)

```mermaid
flowchart LR
    Internet["Internet / External"]
    subgraph HostNet["Layer 0: localnet1 (192.168.1.0/24 MTU 1450)"]
        subgraph Ctrl["controller01 (192.168.1.160)"]
            CtrlSvc["OpenStack Control Plane\n(Keystone, Glance, Nova API, Neutron, Cinder, Horizon)"]
            BrEx["br-ex (172.24.4.1/24)\n+ ens3 MASQUERADE NAT"]
        end
        subgraph Comp["compute01 (192.168.1.7)"]
            CompSvc["Compute Plane\n(nova_compute, nova_libvirt, OVS Agent)"]
        end
    end
    subgraph GuestNet["Layer 2: Tenant Virtual Networks (VXLAN MTU 1400)"]
        ExtNet["ext-net (172.24.4.0/24)\nFIP 172.24.4.122"]
        Router["cs223-router"]
        Net1["cs223-private-net (10.10.0.0/24)"]
        Net2["cs223-net-2 (10.20.0.0/24)"]
        VM1["cs223-test-vm\n(10.10.0.x / FIP 172.24.4.122)"]
        VM2["cs223-vm-2\n(10.20.0.x)"]
    end

    CtrlSvc ---|"Kolla Ansible / Control"| CompSvc
    Net1 --> Router
    Net2 --> Router
    Router --> ExtNet
    ExtNet --> BrEx
    BrEx -->|"Outbound NAT"| Internet
    Net1 --- VM1
    Net2 --- VM2
```

### 2.2 (ข) สถาปัตยกรรม Bonus: OpenStack Swift (SAIO) บน `swift01` แยกจากระบบหลัก
- **`swift01` Instance:** สร้างในโปรเจกต์ `grp25` ของระบบหลัก ใช้ Flavor `t1.tiny` (2 vCPU, 2 GB RAM, 10 GB Root Disk), ระบบปฏิบัติการ Ubuntu 24.04.3 LTS, เชื่อมเครือข่าย `localnet1` (`192.168.1.180`) แยกจากเครือข่ายภายในของคลัสเตอร์หลัก (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`)
- **Security Group (`swift01-sg`):** เปิด Inbound เฉพาะ `TCP 22` (SSH) และ `ICMP` จากวง `192.168.1.0/24` ส่วนพอร์ตบริการ Swift (`6200–6202`, `873`, `8080`) ปิดจากภายนอก (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`)
- **Storage Backend:** แนบ Cinder Volume `swift01-data-20g` (20 GiB, `/dev/vdb`) แล้วแบ่งเป็น 4 GPT partitions ฟอร์แมต XFS (`vdb1`–`vdb4`) Mount แบบถาวรด้วย UUID ที่ `/srv/node/vdb1`–`/srv/node/vdb4` เพื่อจำลองอุปกรณ์เก็บข้อมูล 4 ลูก (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`)
- **Swift SAIO Process:** บริการทั้งหมดของ Swift (`proxy-server`, `account/container/object-server`, `memcached`, `rsync`) ทำงานแบบ loopback บน `127.0.0.1` ภายใน `swift01` (อ้างอิง `swift/02-deployment-and-handover.md`)

```mermaid
flowchart LR
    AdminPC["ผู้ดูแลระบบ / ProxyJump\n(controller01 <CONTROLLER_FLOATING_IP>)"]
    subgraph LocalNet["localnet1 (192.168.1.0/24)"]
        MainCluster["OpenStack 2-Node Cluster\n(controller01 192.168.1.160 / compute01 192.168.1.7)"]
        SG["swift01-sg\nAllow: TCP 22, ICMP (192.168.1.0/24)\nDeny external: 6200-6202, 873, 8080"]
        subgraph SwiftVM["VM: swift01 (192.168.1.180, Ubuntu 24.04.3 LTS)"]
            SAIO["Swift SAIO (127.0.0.1)\nProxy:8080, Acc:6202, Cont:6201, Obj:6200\nMemcached:11211, Rsync:873"]
            Disk["Cinder Volume swift01-data-20g (20 GiB /dev/vdb)\n4x XFS Partitions (/srv/node/vdb1..vdb4)"]
            SAIO -->|"Mount check & xattr"| Disk
        end
    end

    AdminPC -->|"SSH via grp25_key"| SG --> SwiftVM
    MainCluster -.->|"Provision & Attach Cinder Volume"| SwiftVM
```

---

## 3. ผลลัพธ์ที่แสดงว่าทำครบตามขอบเขต (Results & Verification)

### 3.1 การติดตั้ง OpenStack 2-Node (ส่วนของทีม)
- `[TODO-ทีม]` สมาชิกคนที่ 1–2 เพิ่มรายละเอียดขั้นตอนการตั้งค่า `globals.yml`, `multinode` inventory, และการแก้ปัญหาตอนติดตั้ง Kolla Ansible (หลักฐานที่มีในคลังคือ `evidence/01-deployment/01-prechecks.png`, `02-deploy-recap.png`, `03-post-deploy.png`, `evidence/02-services/01-controller-containers.png`–`04-neutron-agents.png`, คอมมิต `52de065`, `f7873ff`)

### 3.2 งานบริหารจัดการระบบ (Administration: RBAC & Quota) — ส่วนของ Pooh (รอบที่ 1, สมาชิกคนที่ 3)
Pooh ดำเนินการตรวจสอบและตั้งค่าการบริหารจัดการผู้เช่าระบบ (Tenant Administration) ทั้งบน Horizon และ CLI ดังนี้:
- **RBAC `(User, Role, Scope)`:** สร้างโปรเจกต์ `project-a` และผู้ใช้ `a-user` พร้อมมอบสิทธิ์บทบาท `member` ภายใต้ขอบเขต `project-a` (อ้างอิง `evidence/05-admin/02-a-user-rbac-overview.png`, `03-cli-router-secgroup-rbac-quota.png`, คอมมิต `f7873ff`)
- **Quota Management:** กำหนดขีดจำกัดทรัพยากรให้ `project-a` และตรวจสอบค่าที่ปรับแล้วผ่าน CLI และ Horizon (อ้างอิง `evidence/05-admin/01-project-a-edit-quotas.png`, `03-cli-router-secgroup-rbac-quota.png`, คอมมิต `f7873ff`)
- **การเชื่อมต่อหลายเครือข่ายและออกอินเทอร์เน็ต:** ตั้งค่า `cs223-net-2` (`10.20.0.0/24`), เชื่อมต่อเข้า `cs223-router` ร่วมกับ `cs223-private-net`, สร้างเครือข่ายภายนอก `ext-net` (`172.24.4.0/24`), จอง Floating IP `172.24.4.122` ให้ `cs223-test-vm` และทดสอบ `ping -c 4 8.8.8.8` ได้ผล `4 transmitted, 4 received, 0% packet loss` (อ้างอิง `evidence/03-vm-validation/06-vm-ssh-inter-subnet.png`–`09-cli-multi-network-floating-ip.png`, `evidence/04-horizon/07-horizon-networks-ext.png`–`11-horizon-instances-multi.png`, คอมมิต `51b2138`)

### 3.3 ตารางสรุปผล Test Cases (`TC-01` ถึง `TC-16`) — ส่วนของ Pooh (รอบที่ 1, สมาชิกคนที่ 3)
ตารางด้านล่างสรุปตามคำนิยามใน `docs/08-qa-test-cases-and-admin.md` และหลักฐานที่มีจริงในโฟลเดอร์ `evidence/` (กรณีที่ยังไม่มีภาพตรงขั้นตอนหรือมีเพียงบางส่วน ระบุ `[TODO-หลักฐาน]` ตามความจริง):

| TC | สิ่งที่ทดสอบ | วิธีทำ | ผลลัพธ์ตามหลักฐานใน Repo | ไฟล์หลักฐาน / คอมมิต |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | เข้าสู่ระบบ Horizon Dashboard | Login เข้า OpenStack Horizon ตรวจหน้า Compute Overview และ Hypervisors | **ผ่าน** — แสดง Horizon Dashboard และ Hypervisors (`controller01`, `compute01`) ชัดเจน | `evidence/04-horizon/01-horizon-dashboard.png` (`52de065`), `evidence/02-services/05-horizon-hypervisors.png` (`f7873ff`) |
| **TC-02** | ตรวจสอบ OpenStack CLI | Source RC file แล้วรันคำสั่ง CLI ดู endpoint/service/resource และเช็กหน้า API Access บน Horizon | **ผ่านบางส่วน** — มีผลรัน OpenStack CLI (`nova`, `neutron`, resource list) แต่ยังไม่มีภาพหน้า Horizon `Project → API Access` `[TODO-หลักฐาน]` | `evidence/02-services/07-cli-services-resources.png` (`0ede6d4`) |
| **TC-03** | ตรวจสอบ Nova Compute Services | ตรวจสถานะ `nova-conductor`, `nova-scheduler`, `nova-compute` (Up) | **ผ่าน** — `openstack compute service list` และตารางบริการแสดงสถานะ Up | `evidence/02-services/03-nova-services.png` (`52de065`), `evidence/02-services/07-cli-services-resources.png` (`0ede6d4`) |
| **TC-04** | ตรวจสอบ Neutron Network Agents | ตรวจสถานะ Open vSwitch, DHCP, L3, Metadata agent (Alive `:-)`) | **ผ่าน** — Neutron agents ทำงานครบทั้งบน Horizon และ CLI | `evidence/02-services/04-neutron-agents.png` (`52de065`), `evidence/02-services/06-horizon-network-agents.png` (`f7873ff`) |
| **TC-05** | ตรวจสอบ Glance Image | ตรวจสอบ `cirros-0.6.3` ใน Horizon Images และ CLI | **ผ่าน** — พบอิมเมจ `cirros-0.6.3` สถานะ Active | `evidence/04-horizon/05-horizon-images.png` (`0ede6d4`), `evidence/02-services/07-cli-services-resources.png` (`0ede6d4`) |
| **TC-06** | สร้าง Flavor | ตรวจสอบ/สร้าง `m1.tiny` (1 vCPU, 512 MB RAM, 1 GB Disk) | **ผ่าน** — พบ Flavor `m1.tiny` ใน Horizon Admin Flavors และ CLI | `evidence/04-horizon/06-horizon-flavors.png` (`0ede6d4`), `evidence/02-services/07-cli-services-resources.png` (`0ede6d4`) |
| **TC-07** | สร้าง Private Network & Subnet | สร้าง `cs223-private-net` (VXLAN) และ `cs223-private-subnet` (`10.10.0.0/24`, MTU `1400`) | **ผ่านบางส่วน** — มีภาพรายการ Network บน Horizon และผล `mtu 1400` ใน guest VM แต่ยังไม่มีภาพ `openstack network show` / `subnet show` ที่แสดง `vxlan` และ `mtu 1400` โดยตรง `[TODO-หลักฐาน]` | `evidence/04-horizon/07-horizon-networks-ext.png` (`51b2138`), `evidence/03-vm-validation/03-cirros-network.png` (`52de065`) |
| **TC-08** | ตั้งค่า Security Group | สร้างกฎ Ingress `ICMP` และ `TCP 22` (SSH) ใน Security Group | **ผ่าน** — แสดงกฎ Ingress ICMP & TCP 22 บน Horizon และ CLI | `evidence/04-horizon/02-security-group-ssh-icmp.png` (`f7873ff`), `evidence/05-admin/03-cli-router-secgroup-rbac-quota.png` (`f7873ff`) |
| **TC-09** | จัดการ Key Pair | สร้าง/นำเข้า SSH Key Pair (`cs223-key`) | **ผ่าน** — พบ Key Pair `cs223-key` ในหน้า Horizon Key Pairs | `evidence/04-horizon/04-key-pairs.png` (`f7873ff`) |
| **TC-10** | Network Topology & Router | ตรวจผัง Network Topology และการเชื่อมต่อ Router | **ผ่าน** — แสดงผัง `cs223-router` เชื่อมกับเครือข่ายบน Horizon | `evidence/04-horizon/03-network-topology.png` (`f7873ff`), `evidence/04-horizon/09-horizon-network-topology-ext.png` (`51b2138`) |
| **TC-11** | สร้าง Virtual Machine (`cs223-test-vm`) | สร้าง VM จาก `cirros-0.6.3` + `m1.tiny` แบบไม่สร้าง Volume (`Create New Volume = No`) | **ผ่านบางส่วน** — มีหลักฐาน VM สถานะ Active แต่ยังไม่มีภาพหน้า Create Instance หรือ CLI `-c volumes_attached` ยืนยันเงื่อนไข `Create New Volume = No` `[TODO-หลักฐาน]` | `evidence/03-vm-validation/01-instance-active.png` (`52de065`), `evidence/04-horizon/11-horizon-instances-multi.png` (`51b2138`) |
| **TC-12** | ตรวจสอบ Network & Console บน VM | Login CirrOS console ตรวจ IP/MTU และ ping DHCP gateway (`10.10.0.2`) | **ผ่าน** — ได้ IP วง `10.10.0.0/24`, MTU `1400`, และ ping gateway สำเร็จ | `evidence/03-vm-validation/02-cirros-console.png` (`52de065`), `03-cirros-network.png` (`52de065`), `04-cirros-ping-gateway.png` (`f7873ff`) |
| **TC-13** | วงจรชีวิต VM (Pause / Unpause) | สั่ง Pause แล้ว Unpause VM `cs223-test-vm` | **ผ่านบางส่วน** — มีภาพตอนสถานะ `Paused` และภาพภายหลังตอน `Active` แต่ยังไม่มีภาพเฉพาะจังหวะหลัง Unpause ทันที `[TODO-หลักฐาน]` | `evidence/03-vm-validation/05-instance-paused.png` (`0ede6d4`), `evidence/04-horizon/11-horizon-instances-multi.png` (`51b2138`) |
| **TC-14** | สร้างโปรเจกต์ RBAC และ Quota | สร้าง `project-a`, `a-user` (role `member`), และตั้ง Quota บน Horizon/CLI | **ผ่าน** — ยืนยันทั้งหน้า Horizon Edit Quotas, RBAC Overview และ CLI | `evidence/05-admin/01-project-a-edit-quotas.png`, `02-a-user-rbac-overview.png`, `03-cli-router-secgroup-rbac-quota.png` (`f7873ff`) |
| **TC-15** | เชื่อมต่อ 2 เครือข่ายผ่าน Virtual Router | สร้าง `cs223-net-2` (`10.20.0.0/24`) + `cs223-vm-2` เชื่อม `cs223-router` แล้ว SSH ข้ามวง | **ผ่าน** — มีภาพ Router Interfaces, VM ทั้ง 2 วง, และ SSH ข้ามจาก `10.10.0.x` ไป `10.20.0.x` | `evidence/03-vm-validation/06-vm-ssh-inter-subnet.png`, `evidence/04-horizon/08-horizon-router-interfaces.png`, `11-horizon-instances-multi.png` (`51b2138`) |
| **TC-16** | External Network, Floating IP & Internet | สร้าง `ext-net` (`172.24.4.0/24`), ตั้ง NAT บน `br-ex`, ผูก Floating IP `172.24.4.122`, SSH & `ping 8.8.8.8` | **ผ่าน** — ทดสอบ `ping -c 4 8.8.8.8` จาก VM ได้ `0% packet loss` และแสดง Floating IP บน Horizon/CLI | `evidence/03-vm-validation/07-controller-br-ex-nat-floating-ip-ssh.jpg`, `08-vm-ping-internet.png`, `09-cli-multi-network-floating-ip.png`, `evidence/04-horizon/10-horizon-floating-ips.png` (`51b2138`) |

---

## 4. อุปสรรค ปัญหาที่พบ และสิ่งที่ยังไม่สำเร็จ (Obstacles & Pending Items)

ส่วนนี้นำเสนอเฉพาะเหตุการณ์จริงที่เกิดระหว่างดำเนินงานโครงงาน:

### 4.1 อุปสรรคที่ 1: VM ออกอินเทอร์เน็ตไม่ได้ (`Destination Host Unreachable`) จากปัญหา Gateway/NAT บน `br-ex`
- **อาการ:** เมื่อผูก Floating IP `172.24.4.122` ให้ `cs223-test-vm` แล้วทดสอบ `ping 8.8.8.8` พบข้อผิดพลาด `From 172.24.4.122 icmp_seq=1 Destination Host Unreachable` (อ้างอิง `evidence/03-vm-validation/08-vm-ping-internet.png`, คอมมิต `51b2138`)
- **สาเหตุ:** อินเทอร์เฟซ `br-ex` บน `controller01` ยังไม่มี IP gateway (`172.24.4.1/24`) และยังไม่มีกฎ NAT (MASQUERADE) ส่งต่อทราฟฟิกจากวง `172.24.4.0/24` ออกทางอินเทอร์เฟซ `ens3` (อ้างอิง `docs/01-project-overview.md`, `evidence/03-vm-validation/07-controller-br-ex-nat-floating-ip-ssh.jpg`)
- **วิธีแก้:** กำหนด IP `172.24.4.1/24` ให้ `br-ex`, เปิด IP forwarding และเพิ่มกฎ `iptables` MASQUERADE บน `ens3` หลังแก้ไขแล้วทดสอบ `ping -c 4 8.8.8.8` สำเร็จ `4 received, 0% packet loss` (อ้างอิง `evidence/03-vm-validation/08-vm-ping-internet.png`)
- **บทเรียน:** การสร้าง `ext-net` บน OpenStack อย่างเดียวยังไม่พอ ต้องเตรียม L3 gateway และ outbound NAT บนโหนดเครือข่าย (`controller01`) ด้วย รวมถึงการตั้งค่า NAT แบบ runtime ยังไม่คงอยู่ถาวรหลังรีบูตโหนดหากไม่ได้บันทึกถาวร (อ้างอิง `docs/01-project-overview.md`)

### 4.2 อุปสรรคที่ 2: สร้าง VM `swift01` ล้มเหลวจาก Nova Volume Timeout 186 วินาที (Cinder ค้าง `downloading`)
- **อาการ:** ระหว่างสร้าง VM `swift01` (รอบที่ 2 Bonus) โดยเลือกให้สร้าง Volume อัตโนมัติ ระบบ Cinder ค้างสถานะ `downloading` ที่ขนาด 20 GiB จน Nova เกิด timeout ที่ **186 วินาที** และ Volume เดิมรหัส `74477da1-...` ค้างอยู่ *(หมายเหตุ: ยังไม่มีภาพ error แรกในคลัง `[TODO-หลักฐาน]`)*
- **สาเหตุ:** การบูตจาก volume พร้อมคัดลอก image ขนาดใหญ่ผ่าน Cinder ใช้เวลานานเกินขีดจำกัดของ Nova ขณะสร้าง VM (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`)
- **วิธีแก้:** เปลี่ยนไปสร้าง VM โดยตั้ง `Create New Volume = No` ให้รัน root disk 10 GB บน ephemeral disk จากอิมเมจ Ubuntu 24.04.3 LTS โดยตรง จากนั้นจึงสร้าง Data Volume เปล่าชื่อ `swift01-data-20g` (`20 GiB`, `Bootable: No`) แยกต่างหากแล้วแนบเข้า `/dev/vdb` ภายหลัง (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`, `swift/evidence/04b-volume-attached.png`)
- **บทเรียน:** ในสภาพแวดล้อมที่มีข้อจำกัดด้าน I/O ควรแยก Root OS disk ออกจาก Data Volume เพื่อลดความเสี่ยง timeout และช่วยแยกข้อมูล Swift ออกจากระบบปฏิบัติการได้ชัดเจน

### 4.3 อุปสรรคส่วนอื่นของทีมระหว่างติดตั้งระบบหลัก
- **ปัญหาพอร์ต MariaDB / ProxySQL:** ใน `docs/09-final-report-draft-and-demo-script.md` บันทึกว่าพบปัญหา MariaDB พอร์ต `3306` เกี่ยวข้องกับ `kolla-proxysql-container.service` (`[TODO-ทีม]` สมาชิกคนที่ 1–2 เพิ่มรายละเอียดอาการ สาเหตุ วิธีแก้ และหลักฐานจริง)

### 4.4 สิ่งที่ยังไม่สำเร็จ / ยังขาดหลักฐานใน Repository
- **เอกสารและผลทดสอบของผู้ใช้ Swift (รอบที่ 2 สมาชิกคนที่ 3):** ในคลังปัจจุบันมีงานถึงขั้น Infrastructure & Storage (`swift/01`) และ SAIO Deployment (`swift/02`) แล้ว แต่ยังไม่มีเอกสาร/ภาพผลการทดสอบฝั่งผู้ใช้ Swift (เช่น `swift stat` / upload-download container จากมุมมองสมาชิกคนที่ 3) (`[TODO-ทีม]`)
- **หลักฐานภาพประกอบบางจุดยังไม่ครบ:** เช่น ภาพ error Nova timeout 186 วินาที และรายละเอียดบางส่วนของ `TC-02`, `TC-07`, `TC-11`, `TC-13` (ดูรายละเอียดใน `docs/12-evidence-gap.md`)

---

## 5. การแบ่งงานภายในกลุ่ม (Team Work Distribution)

> [!NOTE]
> ตารางนี้อ้างอิงชื่อผู้ใช้ Git และไฟล์งานที่ปรากฏจริงใน Repository เท่านั้น ชื่อจริง รหัสนักศึกษา และรายละเอียดส่วนของเพื่อนร่วมทีมให้ทีมเติมในช่อง `[TODO-ทีม]`

| ผู้รับผิดชอบ (Git / ชื่อเล่น) | บทบาท (รอบที่ 1 / รอบที่ 2) | งานหลักที่รับผิดชอบ | ไฟล์หรือคอมมิตที่เป็นหลักฐาน |
| :--- | :--- | :--- | :--- |
| `ronnakrit303` (`[TODO-ทีม]`) | รอบที่ 1: สมาชิกคนที่ 1 (`[TODO-ทีม]` ยืนยันการแบ่งงานกับคนที่ 2) | เตรียมระบบพื้นฐาน/ติดตั้งคลัสเตอร์ OpenStack 2-Node เบื้องต้น และส่งหลักฐานชุดแรก | คอมมิต `52de065`, ภาพชุดแรกใน `evidence/02-services/`, `evidence/03-vm-validation/`, `evidence/04-horizon/01-horizon-dashboard.png` |
| `Phurin` (`[TODO-ทีม]`) | รอบที่ 1: สมาชิกคนที่ 2 (`[TODO-ทีม]`) / รอบที่ 2: สมาชิกคนที่ 2 (Swift SAIO Deployment) | รอบที่ 2 ติดตั้ง OpenStack Swift 2.33.0 แบบ SAIO, ตั้งค่า Ring 3 ชุด (`account`, `container`, `object`), TempAuth และรัน smoke test บน `swift01` | คอมมิต `77411d7`, `swift/02-deployment-and-handover.md`, `swift/evidence/person2-deployment-evidence.txt` |
| **Pooh** (`pooh`, `[TODO-ทีม]` ชื่อ-รหัส) | รอบที่ 1: สมาชิกคนที่ 3 (Testing / Admin / Docs) / รอบที่ 2: สมาชิกคนที่ 1 (Infrastructure & Storage) | **รอบ 1:** ทดสอบ QA `TC-01`–`TC-16`, ตั้งค่า RBAC/Quota (`project-a`), ทำ Virtual Router 2 เครือข่าย (`cs223-net-2`), ตั้ง `ext-net` + Floating IP + NAT ออกอินเทอร์เน็ต, เขียนเอกสาร `docs/08`, `docs/09`, `README.md`<br>**รอบ 2:** ตรวจ Quota `grp25`, สร้าง `swift01-sg` และ VM `swift01`, แก้ปัญหา Nova 186s timeout, ตั้ง Persistent Hostname + `chrony`, แนบ `swift01-data-20g` แบ่ง 4 XFS (`/srv/node/vdb1`–`vdb4`), `chattr +i`, `/etc/fstab` (UUID), ทดสอบ `xattr` 4 อุปกรณ์, ทดสอบ Reboot และส่งต่อเอกสาร `swift/01` พร้อมเบลอข้อมูล | คอมมิต `f7873ff`, `0ede6d4`, `51b2138`, `faeadbb`; `docs/08`, `docs/09`, `README.md`, `evidence/` (ส่วนที่เพิ่ม), `swift/01-infrastructure-plan-and-handover.md`, ภาพ 9 ไฟล์ใน `swift/evidence/` |
| `[TODO-ทีม]` (คนที่ 3 รอบ Swift) | รอบที่ 2: สมาชิกคนที่ 3 (Swift Testing & User Guide — ถ้ามี) | `[TODO-ทีม]` ระบุงานทดสอบการใช้งาน Swift และจัดทำคู่มือ/ผลลัพธ์ (หากมีผู้รับผิดชอบแยก) | `[TODO-ทีม]` (ยังไม่มีไฟล์ใน repo) |

---

## 6. Bonus: OpenStack Swift (SAIO) พร้อมผลลัพธ์

### 6.1 งาน Infrastructure & Storage (`swift01`) — ส่วนของ Pooh (รอบที่ 2, สมาชิกคนที่ 1)
Pooh เตรียมโครงสร้างพื้นฐานและพื้นที่จัดเก็บข้อมูลบน OpenStack สำหรับ Swift SAIO ตามลำดับดังนี้:
1. **ตรวจสอบ Quota โปรเจกต์ `grp25`:** ยืนยันทรัพยากรคงเหลือก่อนสร้างเครื่อง (Instances `2/5`, vCPUs `8/16`, RAM `20/24 GB`, Volumes `2/10`, Storage `80/200 GB`, Floating IPs `4/50`, Security Groups `2/10`) (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`, `swift/evidence/01a-quota-overview.png`, `faeadbb`)
2. **สร้าง Security Group (`swift01-sg`):** กำหนด ID `03b5954c-49d0-49c2-8c30-c83034c83da3` อนุญาต Ingress เฉพาะ `TCP 22` และ `ICMP` จากวง `192.168.1.0/24` เพื่อความปลอดภัย โดยไม่เปิดพอร์ตบริการ Swift ภายนอก (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`, `swift/evidence/02-network-and-sg.png`, `faeadbb`)
3. **สร้าง VM `swift01`:** ใช้ Flavor `t1.tiny` (2 vCPU, 2 GB RAM, 10 GB Root Disk), อิมเมจ Ubuntu 24.04.3 LTS, คีย์ `grp25_key` ได้ IP `192.168.1.180` บน `localnet1` (อ้างอิง `swift/evidence/01b-swift01-instance.png`, `02-network-and-sg.png`, `faeadbb`)
4. **ตั้งค่า Hostname ถาวรและเวลา (NTP):** ตั้ง `preserve_hostname: true` ใน `/etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg` และตรวจ `chrony` ซิงก์เวลาสำเร็จกับ `ntp1.bknix.co.th` (`System clock synchronized: yes`, `NTP service: active`) (อ้างอิง `swift/evidence/03-hostname-and-ntp.jpg`, `faeadbb`)
5. **เตรียม Cinder Volume และพาร์ติชัน XFS 4 อุปกรณ์:** แนบ Volume `swift01-data-20g` (`20 GiB`, `Bootable: No`, Serial `2cbc212a-0a04-4329-a`) เป็น `/dev/vdb` แล้วแบ่งพาร์ติชัน GPT 4 ส่วน ฟอร์แมตเป็น XFS (`swift_vdb1`–`swift_vdb4`), ป้องกันการเขียนทับจุด mount ด้วย `chattr +i`, และบันทึก UUID ลง `/etc/fstab` พร้อมตัวเลือก `noatime,nofail,x-systemd.device-timeout=10s` (อ้างอิง `swift/evidence/04a-lsblk-before-attach.jpg`, `04b-volume-attached.png`, `04c-lsblk-after-mkfs.jpg`, `faeadbb`)
6. **ทดสอบ `xattr` และ Reboot:** ทดสอบ `setfattr`/`getfattr` บน `/srv/node/vdb1`–`vdb4` ได้ผล `PASS` ทั้ง 4 อุปกรณ์ (`user.swift_test="1"`) และทดสอบ `sudo reboot` แล้วกลับเข้ามาตรวจสอบพบว่าทั้ง 4 พาร์ติชัน mount อัตโนมัติครบถ้วน มีพื้นที่พาร์ติชันละ `5.0G` (ใช้ไป `130M`, ว่าง `4.9G`, `3%`) (อ้างอิง `swift/evidence/05-xattr-4-devices.png`, `06-fstab-and-after-reboot.jpg`, `faeadbb`)

### 6.2 ผลลัพธ์การติดตั้งและทดสอบ Swift SAIO — ส่วนของ `Phurin` (รอบที่ 2, สมาชิกคนที่ 2)
หลัง Pooh ส่งต่อสภาพแวดล้อม `swift01` แล้ว `Phurin` ได้ติดตั้งบริการ Swift SAIO และบันทึกผลลัพธ์ไว้ดังนี้ (อ้างอิง `swift/02-deployment-and-handover.md`, `swift/evidence/person2-deployment-evidence.txt`, คอมมิต `77411d7`):
- **ซอฟต์แวร์ที่ติดตั้ง:** `swift 2.33.0`, `python3-swiftclient 4.5.0`, `memcached 1.6.24`, `rsync 3.2.8` ปรับ `workers=1` และ `mount_check=true` โดยใช้ RAM หลังรันบริการทั้งหมด `841 MiB` จาก `1.9 GiB`
- **Ring 3 ประเภท (`account`, `container`, `object`):** ใช้ `part_power=10`, `replicas=3`, รองรับอุปกรณ์ `vdb1`–`vdb4` ทั้ง 4 ชุด โดยมีค่า Balance และ Dispersion เป็น `0.00`
- **สถานะบริการและ Smoke Test:** บริการทั้งหมดรันบน `127.0.0.1` (`8080`, `6200–6202`, `11211`, `873`), `healthcheck` ตอบ `OK`, และทดสอบอัปโหลด/ดาวน์โหลดผ่าน TempAuth (`test:tester`) ได้ค่า MD5 ตรงกัน (`ab11044a45184c41b22db716fcde3d7c`)

---

## 7. แนวคิดต่อยอดแบบสั้นๆ (Future Work)

1. **ทำให้กฎ NAT บน `br-ex` คงอยู่ถาวร:** บันทึกคอนฟิก IP ของ `br-ex` และกฎ `iptables` MASQUERADE ผ่าน Netplan/systemd หรือ `iptables-persistent` เพื่อไม่ให้หลุดเมื่อรีบูต `controller01` (อ้างอิง `docs/01-project-overview.md`)
2. **เปิดใช้ Keystone Auth กับ Swift และทดสอบแบบหลายโหนด:** ยกระดับ Swift SAIO จาก TempAuth บน `127.0.0.1` ไปผูกกับ Keystone ของคลัสเตอร์หลัก และแยก storage node เพื่อทดสอบความทนทานระดับโหนดจริง (อ้างอิง `swift/02-deployment-and-handover.md`)
3. **เปิดระบบ High Availability และ Monitoring:** นำ `haproxy`/`proxysql` และระบบเฝ้าระวังกลับมาเปิดใช้งานบนสภาพแวดล้อมที่มีทรัพยากร RAM/CPU เพียงพอ

---

## 8. แหล่งอ้างอิง (References)

1. เอกสารภายในคลังโครงงาน: `README.md`, `docs/01-project-overview.md`, `docs/02-architecture.md`, `docs/07-handover.md`, `docs/08-qa-test-cases-and-admin.md`, `docs/09-final-report-draft-and-demo-script.md`
2. เอกสารส่วนเสริม OpenStack Swift (SAIO): `swift/01-infrastructure-plan-and-handover.md`, `swift/02-deployment-and-handover.md`, `swift/evidence/person2-deployment-evidence.txt`
3. หลักฐานภาพถ่ายหน้าจอและประวัติ Git: โฟลเดอร์ `evidence/` และ `swift/evidence/`, คอมมิต `52de065`, `f7873ff`, `0ede6d4`, `51b2138`, `faeadbb`, `77411d7`
4. เอกสารทางการที่ใช้ประกอบการทำงาน: `[TODO-ทีม]` *(เช่น OpenStack 2026.1 / Kolla Ansible Documentation และ OpenStack Swift SAIO Documentation ตามที่สมาชิกแต่ละส่วนใช้อ้างอิงจริง)*

---

## รายการ `[TODO]` ที่ต้องเติมก่อนส่ง PDF
- `[TODO-ทีม]` เติมชื่อ-นามสกุลจริง รหัสนักศึกษา และตรวจสอบเลข Assignment ในส่วนหัวรายงาน
- `[TODO]` แนบลิงก์วิดีโอสาธิต (Demo Video URL) หลังถ่ายทำตาม `docs/11-demo-script.md`
- `[TODO-ทีม]` เติมรายละเอียดการติดตั้งคลัสเตอร์ของสมาชิกคนที่ 1–2 ในข้อ 3.1, ปัญหา MariaDB/ProxySQL ในข้อ 4.3, และงาน Swift คนที่ 3 (ถ้ามี) ในข้อ 4.4 / ข้อ 6
- `[TODO-หลักฐาน]` ตัดสินใจเก็บภาพที่ขาดเพิ่มเติมตามรายการใน `docs/12-evidence-gap.md` หรือปรับคำอธิบายในตาราง `TC-01`–`TC-16` ให้ตรงตามภาพที่ส่งจริง
