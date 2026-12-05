# ร่างฉบับปรับปรุงสำหรับ Testing.docx (ตาม Checklist A–F)

> **คำแนะนำก่อนคัดลอกลง `Testing.docx` (Checklist A & F):**
> 1. **ฟอนต์และรูปแบบ:** เมื่อนำเนื้อหาไปวางใน Word / Google Docs ให้จัดฟอนต์เป็น **TH Sarabun** (เช่น `TH Sarabun New`) และเรียบเรียงประโยคสั้น ๆ เหล่านี้ใหม่ด้วยคำพูดของตนเองให้อธิบายได้ทุกประโยค
> 2. **การเรียงเลขหัวข้อ:** เอกสารนี้จัดลำดับเริ่มต้นจาก **1.** → **2.** → **3.** (และ **4.** สำหรับย้ายไปบทรวมท้ายเล่ม) หากผู้รวมเล่มนำส่วนนี้ไปต่อจากบทติดตั้งของเพื่อน (เช่น บทที่ 3.2) สามารถปรับเลขหัวข้อใหญ่ให้เรียงต่อกันตามโครงเล่มจริงได้ทันที
> 3. **ความครบถ้วนของหลักฐาน (`TC-01`–`TC-16`):** ครบทั้ง **16/16 ข้อ (ผ่านทั้งหมด)** พร้อมไฟล์ภาพใน `evidence/` และ `swift/evidence/` ไม่มี `[TODO]` หรือข้อความค้างในตารางแล้ว

---

## 1. ภาพรวมการทดสอบและสภาพแวดล้อม (Testing & Administration Overview)

### 1.1 เป้าหมาย วิธีเข้าใช้งาน และโหนดที่เกี่ยวข้อง
การทดสอบและบริหารจัดการระบบมีเป้าหมายเพื่อตรวจสอบว่าคลัสเตอร์ OpenStack 2026.1 แบบ 2 โหนด ทำงานได้ครบตามขอบเขต ได้แก่ บริการพื้นฐานของระบบ, เครือข่ายเสมือน, วงจรชีวิตของ VM, การควบคุมสิทธิ์แบบ RBAC, การกำหนด Quota และความพร้อมของโครงสร้างพื้นฐานสำหรับส่วนเสริม OpenStack Swift (SAIO)

- **วิธีเข้าใช้งานระบบหลัก (Inner OpenStack):**
  - **Horizon Dashboard:** เข้าผ่าน SSH Local Port Forwarding ที่ `http://127.0.0.1:8080` และใช้งานคอนโซล noVNC ผ่าน SSH Tunnel พอร์ต `6080`
  - **OpenStack CLI:** ใช้งานบน `controller01` โดยโหลดสภาพแวดล้อม `source /etc/kolla/admin-openrc.sh` และเรียกคำสั่งผ่าน `~/openstack-cli-venv/bin/openstack`
- **โหนดที่ใช้ในขอบเขตงาน:**
  - `controller01` (`192.168.1.160`) — โหนดควบคุมหลักของ OpenStack 2026.1 และจุดรัน CLI
  - `compute01` (`192.168.1.7`) — โหนดประมวลผล KVM สำหรับรัน Guest VM
  - `swift01` (`192.168.1.180`) — VM แยกสำหรับติดตั้งส่วนเสริม OpenStack Swift (SAIO) โดยใช้ระบบปฏิบัติการ Ubuntu Server `24.04.3 LTS` ทั้งหมด

### 1.2 การแยกชั้นระบบ (Layer 0 กับ Layer 1)
- **Layer 0 (Outer OpenStack — ระบบของมหาวิทยาลัย, Project `grp25`):** เป็นโครงสร้างพื้นฐานชั้นนอกบนเครือข่าย `localnet1` (`192.168.1.0/24`, MTU `1450`) ทำหน้าที่โฮสต์เครื่อง `controller01`, `compute01` และ VM แยกชื่อ `swift01` พร้อม Cinder Volume `swift01-data-20g` (`20 GiB`)
- **Layer 1 (Inner OpenStack — ระบบของกลุ่ม 25):** เป็นระบบ OpenStack `2026.1` ที่กลุ่มติดตั้งด้วย Kolla Ansible `22.2.1.dev36` (Ansible Core `2.19.15`, ตั้งค่า `enable_cinder: false`) ใช้สร้างเครือข่ายเสมือน VXLAN MTU `1400`, Router, Quota/RBAC และ Guest VM ทดสอบ (`cs223-test-vm`, `cs223-vm-2`)

### 1.3 คำอธิบายสัญลักษณ์ผลการทดสอบ
- **ผ่าน:** ทดสอบสำเร็จตามขั้นตอนและมีหลักฐานยืนยันครบทุกเงื่อนไขของ Test Case
- **ผ่านบางส่วน:** ระบบทำงานได้จริง แต่หลักฐานที่มีในขณะตรวจยังไม่ครอบคลุมบางเงื่อนไขย่อย
- **ไม่ผ่าน:** การทดสอบล้มเหลวหรือไม่สามารถดำเนินการได้

---

## 2. การทดสอบและบริหารจัดการระบบ OpenStack หลัก (`TC-01`–`TC-16`)

### 2.1 ตารางสรุปผลการทดสอบ `TC-01`–`TC-16`

| รหัสและหัวข้อ | วิธีทดสอบ | ผลลัพธ์ | ไฟล์หลักฐาน |
| :--- | :--- | :--- | :--- |
| **TC-01:** ตรวจสอบ Docker Containers บน 2 โหนด | รัน `sudo docker ps` บน `controller01` (`192.168.1.160`) และ `compute01` (`192.168.1.7`) | **ผ่าน** — Containers หลักของ OpenStack ทำงานครบในสถานะ `Up` / `(healthy)` | `evidence/02-services/01-controller-containers.png`, `evidence/02-services/02-compute-containers.png` |
| **TC-02:** ตรวจสอบ Keystone และ Services | โหลด `admin-openrc.sh` แล้วรัน `openstack token issue`, `openstack service list` และเปิดหน้า `Project → API Access` | **ผ่าน** — ออก Token สำเร็จและแสดง 5 บริการหลัก (`Compute`, `Identity`, `Image`, `Network`, `Placement`) ทั้งบน CLI และหน้า Horizon `Project → API Access` | `evidence/02-services/07-cli-services-resources.png`, `evidence/04-horizon/12-horizon-api-access.png` |
| **TC-03:** ตรวจสอบ Nova Compute และ Hypervisor | รัน `openstack compute service list`, `openstack hypervisor list` และตรวจหน้า `Admin → Compute → Hypervisors` | **ผ่าน** — `nova-scheduler`, `nova-conductor`, `nova-compute` สถานะ `enabled / up` และเห็น `compute01` (`4 vCPUs`, RAM ~`9.9 GB`) | `evidence/02-services/03-nova-services.png`, `evidence/02-services/05-horizon-hypervisors.png` |
| **TC-04:** ตรวจสอบ Neutron Network Agents | รัน `openstack network agent list` และเปิดหน้า `Admin → System → Network Agents` | **ผ่าน** — พบ Agent ครบ **5 ตัว** (Metadata, DHCP, L3, OVS บน `controller01` และ OVS บน `compute01`) สถานะ `:-)` / `UP` | `evidence/02-services/04-neutron-agents.png`, `evidence/02-services/06-horizon-network-agents.png` |
| **TC-05:** ตรวจสอบ Image ใน Glance | รัน `openstack image list` และเปิดหน้า `Project → Compute → Images` | **ผ่าน** — พบอิมเมจ `cirros-0.6.3` สถานะ `active`, format `qcow2` | `evidence/04-horizon/05-horizon-images.png`, `evidence/02-services/07-cli-services-resources.png` |
| **TC-06:** ตรวจสอบ Flavor | รัน `openstack flavor list` และเปิดหน้า `Admin → Compute → Flavors` | **ผ่าน** — พบ Flavor `cs223.tiny` (`1 vCPU`, `512 MB RAM`, `1 GB Disk`, Public) | `evidence/04-horizon/06-horizon-flavors.png`, `evidence/02-services/07-cli-services-resources.png` |
| **TC-07:** สร้าง Private Network และ Subnet | สร้าง `cs223-private-net` (`vxlan`, MTU `1400`) และ `cs223-private-subnet` (`10.10.10.0/24`, GW `10.10.10.1`, DHCP `10.10.10.100–200`) | **ผ่าน** — เครือข่าย `cs223-private-net` สถานะ `ACTIVE` (`provider:network_type = vxlan`, `mtu = 1400`) และซับเน็ต `10.10.10.0/24` เปิด DHCP (`10.10.10.100-10.10.10.200`) | `evidence/04-horizon/07-horizon-networks-ext.png`, `evidence/03-vm-validation/03-cirros-network.png`, `evidence/02-services/08-cli-private-network-vxlan-mtu.png` |
| **TC-08:** สร้าง Virtual Router และเชื่อมซับเน็ต | รัน `openstack router create cs223-router` และต่อ interface ของ `cs223-private-subnet` (`10.10.10.1`) | **ผ่าน** — `cs223-router` สถานะ `ACTIVE` และเชื่อมต่อกับซับเน็ตสำเร็จ | `evidence/04-horizon/03-network-topology.png`, `evidence/04-horizon/08-horizon-router-interfaces.png`, `evidence/05-admin/03-cli-router-secgroup-rbac-quota.png` |
| **TC-09:** สร้าง Security Group `SSH-ICMP` | สร้าง SG `SSH-ICMP` เพิ่มกฎ Ingress `ICMP` และ `TCP 22` แล้วผูกกับ `cs223-test-vm` | **ผ่าน** — กฎเปิด ICMP และ SSH แสดงครบถ้วนและผูกเข้า VM แล้ว | `evidence/04-horizon/02-security-group-ssh-icmp.png`, `evidence/05-admin/03-cli-router-secgroup-rbac-quota.png` |
| **TC-10:** สร้างคู่คีย์ Key Pair | สร้าง `cs223-key` ผ่าน CLI/Horizon (`Project → Compute → Key Pairs`) | **ผ่าน** — แสดงชื่อ `cs223-key` และ Fingerprint โดยไม่เปิดเผย Private Key | `evidence/04-horizon/04-key-pairs.png` |
| **TC-11:** สร้าง CirrOS VM (`cs223-test-vm`) | สร้าง VM จาก `cirros-0.6.3` + `cs223.tiny` โดยเลือก `Create New Volume = No` (เนื่องจากปิด Cinder) | **ผ่าน** — VM `cs223-test-vm` สถานะ `ACTIVE` บน `compute01` (`cirros-0.6.3`, `cs223.tiny`, IP `10.10.10.117`) และช่อง `volumes_attached` ว่าง ยืนยันไม่ใช้ Cinder Volume | `evidence/03-vm-validation/01-instance-active.png`, `evidence/04-horizon/01-horizon-dashboard.png`, `evidence/03-vm-validation/10-instance-no-volume-check.png` |
| **TC-12:** ทดสอบคอนโซล noVNC และเครือข่าย | เปิดคอนโซลผ่าน SSH Tunnel พอร์ต `6080` รัน `ip -4 addr show eth0`, `ping 10.10.10.100` และ `ping 10.10.10.1` | **ผ่าน** — ได้ `10.10.10.117/24`, `mtu 1400` และ ping DHCP/Gateway สำเร็จ `0% packet loss` | `evidence/03-vm-validation/02-cirros-console.png`, `evidence/03-vm-validation/03-cirros-network.png`, `evidence/03-vm-validation/04-cirros-ping-gateway.png` |
| **TC-13:** ทดสอบวงจรชีวิต VM (Pause / Unpause) | สั่ง Pause และ Unpause `cs223-test-vm` บน Horizon/CLI | **ผ่าน** — บันทึกสถานะ `Paused` และยืนยันการกลับมาทำงานปกติ (`status = ACTIVE`, `vm_state = active`, `power_state = Running`) | `evidence/03-vm-validation/05-instance-paused.png`, `evidence/04-horizon/11-horizon-instances-multi.png`, `evidence/03-vm-validation/11-instance-unpaused-active.png` |
| **TC-14:** งาน Admin (RBAC และ Quota) | สร้าง `Project-A`, `A-user` (role `member`), ปรับ Quota (`Instances=5`, `VCPUs=4`, `RAM=4096`, `Ports=200`) แล้วล็อกอิน `A-user` | **ผ่าน** — ได้ Tuple `(A-user, member, Project-A)`, ค่า Limit ตรงตามตั้ง และเมนูซ้ายของ `A-user` ไม่มีสิทธิ์ `Admin` | `evidence/05-admin/01-project-a-edit-quotas.png`, `evidence/05-admin/02-a-user-rbac-overview.png`, `evidence/05-admin/03-cli-router-secgroup-rbac-quota.png` |
| **TC-15:** Router เชื่อม 2 เครือข่ายข้ามซับเน็ต | สร้าง `cs223-net-2` (`10.20.20.0/24`) ต่อ `cs223-router`, สร้าง `cs223-vm-2` (`10.20.20.78`) แล้ว `ssh` ข้ามจาก `10.10.10.117` | **ผ่าน** — `ssh cirros@10.20.20.78` ข้ามซับเน็ตผ่าน `cs223-router` สำเร็จ | `evidence/03-vm-validation/06-vm-ssh-inter-subnet.png`, `evidence/04-horizon/08-horizon-router-interfaces.png`, `evidence/04-horizon/11-horizon-instances-multi.png` |
| **TC-16:** External Network, Floating IP และ Internet Egress | สร้าง `ext-net` (`172.24.4.0/24`), ตั้ง `br-ex` `172.24.4.1/24` + `iptables MASQUERADE` ออก `ens3`, ผูก FIP `172.24.4.122`, ทดสอบ `ssh` และ `ping -c 4 8.8.8.8` **(ดูอุปสรรค 4.1)** | **ผ่าน** — เชื่อมต่อ `ssh` ผ่าน FIP สำเร็จ และ `ping -c 4 8.8.8.8` ได้ `4 received, 0% packet loss` | `evidence/03-vm-validation/07-controller-br-ex-nat-floating-ip-ssh.jpg`, `evidence/03-vm-validation/08-vm-ping-internet.png`, `evidence/03-vm-validation/09-cli-multi-network-floating-ip.png`, `evidence/04-horizon/09-horizon-network-topology-ext.png`, `evidence/04-horizon/10-horizon-floating-ips.png` |

---

### 2.2 หลักฐานการทดสอบรายขั้นตอน (จัดกลุ่ม `TC-01`–`TC-16`)

> **การตรวจสอบความปลอดภัยของภาพทั้งหมด:** ภาพหลักฐานในกลุ่ม `evidence/` ทุกไฟล์ไม่มีรหัสผ่าน, Auth Token หรือเนื้อหา SSH Private Key ปรากฏในภาพ

#### กลุ่มที่ 1: ความพร้อมของบริการหลักและทรัพยากรพื้นฐาน (`TC-01`–`TC-06`)
- **วัตถุประสงค์:** ยืนยันว่า Container, API Service, Hypervisor, Neutron Agent, Image และ Flavor บนทั้ง 2 โหนดพร้อมสำหรับการสร้าง VM
- **ขั้นตอน:**
  1. ตรวจสอบ Container บน `controller01` และ `compute01` ด้วยคำสั่ง `sudo docker ps`
  2. โหลด `admin-openrc.sh` แล้วตรวจรายชื่อ Service, Hypervisor และ Network Agent ผ่าน CLI
  3. ตรวจสอบหน้า Horizon (`Admin → Compute → Hypervisors`, `Admin → System → Network Agents`, `Images`, `Flavors`)
- **รายการรูปภาพประกอบ:**

| เลขรูป | ชื่อไฟล์ใน Repo | คำบรรยายใต้ภาพและจุดที่พิสูจน์ผล |
| :--- | :--- | :--- |
| **รูปที่ 1** | `evidence/02-services/01-controller-containers.png` | รายการ Container บน `controller01` ช่อง Status แสดงสถานะ `Up` / `(healthy)` ครบทุกบริการควบคุม |
| **รูปที่ 2** | `evidence/02-services/02-compute-containers.png` | รายการ Container บน `compute01` แสดง `nova_compute`, `nova_libvirt` และ OVS agent สถานะ `Up` |
| **รูปที่ 3** | `evidence/02-services/03-nova-services.png` | ผล CLI `openstack compute service list` แสดงคอลัมน์ State เป็น `up` บนทั้ง `controller01` และ `compute01` |
| **รูปที่ 4** | `evidence/02-services/04-neutron-agents.png` | ผล CLI `openstack network agent list` แสดง Agent ครบ 5 ตัว มี Alive เป็น `:-)` |
| **รูปที่ 5** | `evidence/02-services/05-horizon-hypervisors.png` | หน้า Horizon Hypervisors ยืนยันการเห็น `compute01` พร้อมทรัพยากร vCPU/RAM |
| **รูปที่ 6** | `evidence/02-services/06-horizon-network-agents.png` | หน้า Horizon Network Agents ยืนยันสถานะ `UP` และ `Alive` ครบทั้ง 5 ตัว |
| **รูปที่ 7** | `evidence/02-services/07-cli-services-resources.png` | ผล CLI รวมรายการ Service, Image (`cirros-0.6.3`) และ Flavor (`cs223.tiny`) |
| **รูปที่ 8** | `evidence/04-horizon/05-horizon-images.png` | หน้า Horizon Images แสดง `cirros-0.6.3` สถานะ `Active` และรูปแบบ `QCOW2` |
| **รูปที่ 9** | `evidence/04-horizon/06-horizon-flavors.png` | หน้า Horizon Flavors แสดง `cs223.tiny` (`1 vCPU`, `512 MB RAM`, `1 GB Disk`) |
| **รูปที่ 10** | `evidence/04-horizon/12-horizon-api-access.png` | หน้า Horizon `Project → API Access` แสดง Service Endpoints ครบทั้ง 5 บริการ และปุ่ม Download OpenStack RC File |

- **เกณฑ์ผ่าน:** บริการหลัก, API Access Endpoints และ Agent ทุกตัวต้อง `up` / `:-)` และพบ Image กับ Flavor ครบตามแผน

#### กลุ่มที่ 2: เครือข่ายภายใน, Virtual Router, Security Group และ Key Pair (`TC-07`–`TC-10`)
- **วัตถุประสงค์:** ยืนยันว่าเครือข่ายภายในแบบ VXLAN, Virtual Router, กฎไฟร์วอลล์และคีย์ SSH ถูกสร้างและเชื่อมโยงถูกต้อง
- **ขั้นตอน:**
  1. สร้าง `cs223-private-net` และซับเน็ต `10.10.10.0/24` (GW `10.10.10.1`, DHCP `10.10.10.100–200`)
  2. สร้าง `cs223-router` และเพิ่ม interface ของ `cs223-private-subnet`
  3. สร้าง Security Group `SSH-ICMP` (เปิด Ingress `ICMP` และ `TCP 22`) และ Key Pair `cs223-key`
- **รายการรูปภาพประกอบ:**

| เลขรูป | ชื่อไฟล์ใน Repo | คำบรรยายใต้ภาพและจุดที่พิสูจน์ผล |
| :--- | :--- | :--- |
| **รูปที่ 11** | `evidence/04-horizon/07-horizon-networks-ext.png` | ตาราง Networks บน Horizon แสดง `cs223-private-net` พร้อมซับเน็ต `10.10.10.0/24` สถานะ `Active` |
| **รูปที่ 12** | `evidence/02-services/08-cli-private-network-vxlan-mtu.png` | ผล CLI `network show` และ `subnet show` ยืนยัน `provider:network_type = vxlan`, `mtu = 1400`, DHCP Pool `10.10.10.100-10.10.10.200` |
| **รูปที่ 13** | `evidence/04-horizon/03-network-topology.png` | ผัง Network Topology แสดง `cs223-router` เชื่อมกับวง `cs223-private-net` |
| **รูปที่ 14** | `evidence/04-horizon/08-horizon-router-interfaces.png` | แท็บ Interfaces ของ `cs223-router` ยืนยันพอร์ต `10.10.10.1` และ `10.20.20.1` สถานะ `Active` |
| **รูปที่ 15** | `evidence/04-horizon/02-security-group-ssh-icmp.png` | กฎใน Security Group `SSH-ICMP` แสดง Ingress `ICMP` และ `TCP 22` ชัดเจน |
| **รูปที่ 16** | `evidence/04-horizon/04-key-pairs.png` | รายการ Key Pairs แสดง `cs223-key` และค่า Fingerprint โดยไม่แสดง Private Key |
| **รูปที่ 17** | `evidence/05-admin/03-cli-router-secgroup-rbac-quota.png` | ผล CLI ยืนยัน `router`, กฎ `SSH-ICMP`, role assignment และ quota ร่วมกัน |

- **เกณฑ์ผ่าน:** Network (`vxlan`, `mtu 1400`), Router Interface, Security Group rules และ Key Pair ปรากฏในสถานะพร้อมใช้งาน

#### กลุ่มที่ 3: การสร้าง VM, คอนโซล noVNC และวงจรชีวิต VM (`TC-11`–`TC-13`)
- **วัตถุประสงค์:** ยืนยันว่า `compute01` รัน Guest VM ด้วย KVM ได้จริง เข้าใช้งานผ่าน noVNC และควบคุมสถานะ VM ได้
- **ขั้นตอน:**
  1. สร้าง `cs223-test-vm` จาก `cirros-0.6.3` และ `cs223.tiny` โดยไม่สร้าง Cinder Volume (`Create New Volume = No`)
  2. เปิด noVNC ผ่าน SSH Tunnel พอร์ต `6080` ตรวจ `ip -4 addr show eth0` และทดสอบ `ping` ไปยัง DHCP/Gateway
  3. ทดสอบสั่ง Pause และ Unpause ตัวเครื่องบน Horizon และตรวจสอบสถานะกลับมาเป็น `ACTIVE` / `Running`
- **รายการรูปภาพประกอบ:**

| เลขรูป | ชื่อไฟล์ใน Repo | คำบรรยายใต้ภาพและจุดที่พิสูจน์ผล |
| :--- | :--- | :--- |
| **รูปที่ 18** | `evidence/04-horizon/01-horizon-dashboard.png` | หน้า Compute Overview แสดงการสร้าง Instance และทรัพยากรใช้งานบน Horizon |
| **รูปที่ 19** | `evidence/03-vm-validation/01-instance-active.png` | รายการ Instances แสดง `cs223-test-vm` สถานะ `Active` ได้ IP `10.10.10.117` บน `compute01` |
| **รูปที่ 20** | `evidence/03-vm-validation/10-instance-no-volume-check.png` | ผล CLI `openstack server show cs223-test-vm` แสดงช่อง `volumes_attached` ว่าง ยืนยันไม่ใช้ Cinder Volume |
| **รูปที่ 21** | `evidence/03-vm-validation/02-cirros-console.png` | หน้าต่าง noVNC ล็อกอินเข้า CirrOS สำเร็จ ยืนยันการทำงานของ KVM บน `compute01` |
| **รูปที่ 22** | `evidence/03-vm-validation/03-cirros-network.png` | ผล `ip -4 addr show eth0` ใน CirrOS แสดง IP `10.10.10.117/24` และ `mtu 1400` |
| **รูปที่ 23** | `evidence/03-vm-validation/04-cirros-ping-gateway.png` | ผล `ping` ไปยัง `10.10.10.100` และ `10.10.10.1` ได้รับตอบกลับครบ `0% packet loss` |
| **รูปที่ 24** | `evidence/03-vm-validation/05-instance-paused.png` | ตาราง Instances แสดงสถานะ `Paused` ขณะทดสอบวงจรชีวิต VM |
| **รูปที่ 25** | `evidence/03-vm-validation/11-instance-unpaused-active.png` | ผล CLI ยืนยัน VM กลับมาทำงานปกติหลัง Unpause (`status = ACTIVE`, `vm_state = active`, `power_state = Running`) |

- **เกณฑ์ผ่าน:** VM สถานะ `ACTIVE` โดยไม่ใช้ Volume, รับ IP/MTU ถูกต้อง, ping gateway ผ่าน และเปลี่ยนสถานะ Pause/Unpause กลับมา `Running` ได้ครบ

#### กลุ่มที่ 4: งานบริหารจัดการ RBAC และ Quota (`TC-14`)
- **วัตถุประสงค์:** พิสูจน์การแยกสิทธิ์ผู้เช่าด้วย Tuple `(User, Role, Scope)` และการจำกัดทรัพยากรตาม Quota
- **ขั้นตอน:**
  1. สร้างโปรเจกต์ `Project-A` และปรับ Quota (`Instances=5`, `VCPUs=4`, `RAM=4096 MB`, `Ports=200`)
  2. สร้างผู้ใช้ `A-user` และกำหนดบทบาท `member` ภายใต้ขอบเขต `Project-A`
  3. ล็อกอิน Horizon ด้วย `A-user` เพื่อตรวจเมนูสิทธิ์และตัวเลข Limit Summary
- **รายการรูปภาพประกอบ:**

| เลขรูป | ชื่อไฟล์ใน Repo | คำบรรยายใต้ภาพและจุดที่พิสูจน์ผล |
| :--- | :--- | :--- |
| **รูปที่ 26** | `evidence/05-admin/01-project-a-edit-quotas.png` | หน้า Edit Quotas ของ `Project-A` แสดงค่า `5`, `4`, `4096`, `200` ที่กำหนดไว้ |
| **รูปที่ 27** | `evidence/05-admin/02-a-user-rbac-overview.png` | หน้า Overview หลังล็อกอินด้วย `A-user` แสดง Limit ตรงตาม Quota และแถบซ้ายไม่มีเมนู `Admin` |

- **เกณฑ์ผ่าน:** `A-user` เข้าสู่ `Project-A` ได้, เห็น Quota ตามที่ตั้ง, และไม่มีเมนูระดับ `Admin`

#### กลุ่มที่ 5: เชื่อมต่อ 2 ซับเน็ต, External Network, Floating IP และ Internet Egress (`TC-15`–`TC-16`)
- **วัตถุประสงค์:** ยืนยันการ Routing ข้ามเครือข่ายภายในและการออกสู่อินเทอร์เน็ตผ่าน `ext-net` และ Floating IP
- **ขั้นตอน:**
  1. สร้าง `cs223-net-2` (`10.20.20.0/24`) ต่อเข้า `cs223-router` สร้าง `cs223-vm-2` (`10.20.20.78`) แล้ว `ssh` จาก `cs223-test-vm`
  2. สร้าง `ext-net` (`172.24.4.0/24`) ผูกเป็น External Gateway (`172.24.4.195`) ของ `cs223-router`
  3. ตั้ง IP `172.24.4.1/24` บน `br-ex` คู่กับ `iptables MASQUERADE` บน `ens3` ของ `controller01` และผูก FIP `172.24.4.122`
  4. ทดสอบ `ssh cirros@172.24.4.122` และ `ping -c 4 8.8.8.8` จากภายใน VM
- **รายการรูปภาพประกอบ:**

| เลขรูป | ชื่อไฟล์ใน Repo | คำบรรยายใต้ภาพและจุดที่พิสูจน์ผล |
| :--- | :--- | :--- |
| **รูปที่ 28** | `evidence/04-horizon/11-horizon-instances-multi.png` | แสดง VM ทั้ง `cs223-test-vm` (`10.10.10.117`, FIP `172.24.4.122`) และ `cs223-vm-2` (`10.20.20.78`) สถานะ `Active` |
| **รูปที่ 29** | `evidence/03-vm-validation/06-vm-ssh-inter-subnet.png` | ผล `ssh cirros@10.20.20.78` จาก `cs223-test-vm` แสดง hostname `cs223-vm-2` และ IP `10.20.20.78` |
| **รูปที่ 30** | `evidence/04-horizon/09-horizon-network-topology-ext.png` | ผัง Topology แสดง `ext-net` ↔ `cs223-router` ↔ 2 เครือข่ายภายในครบชุด |
| **รูปที่ 31** | `evidence/04-horizon/10-horizon-floating-ips.png` | หน้า Floating IPs แสดง `172.24.4.122` ผูกอยู่กับพอร์ตของ `cs223-test-vm` |
| **รูปที่ 32** | `evidence/03-vm-validation/07-controller-br-ex-nat-floating-ip-ssh.jpg` | ค่า `br-ex` + `iptables MASQUERADE` บน `controller01` และผล `ssh` เข้า `172.24.4.122` |
| **รูปที่ 33** | `evidence/03-vm-validation/08-vm-ping-internet.png` | เปรียบเทียบก่อนแก้ (`Destination Host Unreachable`) และหลังแก้ (`ping -c 4 8.8.8.8` `0% packet loss`) |
| **รูปที่ 34** | `evidence/03-vm-validation/09-cli-multi-network-floating-ip.png` | ผล CLI แสดง Router external gateway, Floating IP list และ Server list |

- **เกณฑ์ผ่าน:** VM ทั้งสองซับเน็ต SSH หากันข้าม Router ได้, SSH ผ่าน FIP เข้า VM ได้, และ `ping 8.8.8.8` สำเร็จ `0% packet loss`

---

## 3. ส่วนเสริม OpenStack Swift (SAIO) — Infrastructure & Storage (`swift01`)

ส่วนเสริมนี้จัดทำบน OpenStack ชั้นนอก (Layer 0, Project `grp25`) โดยสร้าง VM แยกชื่อ `swift01` เพื่อติดตั้ง **Swift All-in-One (SAIO)** แบบ Standalone + TempAuth ไม่กระทบกับคลัสเตอร์หลัก OpenStack 2026.1 บน `controller01` และ `compute01` ผู้รับผิดชอบส่วน Infrastructure & Storage (สมาชิกคนที่ 1 ของรอบ Swift) ดำเนินการเตรียม Quota, Security Group, VM, Hostname ถาวร, เวลา NTP, Volume 20 GiB แบ่ง 4 พาร์ติชัน XFS (`/srv/node/vdb1`–`vdb4`), ทดสอบ `xattr` และ Reboot ก่อนส่งมอบให้คนที่ 2 (`Phurin`) ติดตั้งบริการ Swift (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`, `swift/02-deployment-and-handover.md`)

> **ความสอดคล้องกับงานส่วนของเพื่อน (`Phurin`):** การตั้งค่าใน `swift01-sg` ไม่เปิดพอร์ต `8080`, `6200–6202` และ `873` ออกภายนอก ตรงกับค่าฝั่งติดตั้งใน `swift/02-deployment-and-handover.md` ที่ให้ `swift-proxy` ผูกกับ `127.0.0.1:8080` เท่านั้น และให้ผู้ใช้ทดสอบเชื่อมต่อ API ผ่าน **SSH Tunnel (`-L 8080:127.0.0.1:8080`)** ผ่าน `controller01`

### 3.1 ตารางสรุปงาน Infrastructure & Storage (`swift01`)

| งาน | วิธีดำเนินการ | ผลลัพธ์ | หลักฐาน |
| :--- | :--- | :--- | :--- |
| **1. ตรวจ Quota โปรเจกต์ `grp25`** | ตรวจสอบทรัพยากรคงเหลือบน Horizon OpenStack ชั้นนอก (`Project → Compute → Overview`) | **ผ่าน** — เหลือ Quota เพียงพอ (Instances `2/5`, vCPUs `8/16`, RAM `20/24 GB`, Volumes `2/10`, Storage `80/200 GB`, FIP `4/50`, SG `2/10`) | `swift/evidence/01a-quota-overview.png` |
| **2. สร้าง Security Group (`swift01-sg`)** | สร้าง SG `swift01-sg` (`03b5954c-49d0-49c2-8c30-c83034c48da3`) เปิด Inbound เฉพาะ `TCP 22` และ `ICMP` จาก `192.168.1.0/24` | **ผ่าน** — พอร์ตบริการภายใน Swift (`6200–6202`, `873`, `8080`) ไม่ถูกเปิดออกสู่ภายนอก | `swift/evidence/02-network-and-sg.png` |
| **3. สร้าง VM `swift01`** | สร้าง Instance `swift01` (Flavor `t1.tiny`: 2 vCPU, 2 GB RAM, 10 GB Root Disk, Ubuntu `24.04.3 LTS`, `Create New Volume = No`, Key `grp25_key`) **(ดูอุปสรรค 4.2)** | **ผ่าน** — `swift01` สถานะ `Active / Running`, ได้รับ IP `192.168.1.180` บน `localnet1` | `swift/evidence/01b-swift01-instance.png`, `swift/evidence/02-network-and-sg.png` |
| **4. ตั้ง Hostname ถาวร & NTP (`chrony`)** | ตั้ง `hostnamectl set-hostname swift01`, ใส่ `preserve_hostname: true` ใน `/etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg`, ติดตั้ง `chrony`, `xfsprogs`, `attr` | **ผ่าน** — ชื่อเครื่องเป็น `swift01` และ `chrony` ซิงก์เวลากับ `ntp1.bknix.co.th` (`System clock synchronized: yes`) | `swift/evidence/03-hostname-and-ntp.jpg` |
| **5. แนบ Volume 20 GiB และแบ่ง 4 XFS** | ตรวจ `lsblk`, แนบ `swift01-data-20g` (`20GiB`, `Bootable: No`, Serial `2cbc212a-0a04-4329-a`) ที่ `/dev/vdb`, แบ่ง GPT 4 พาร์ติชัน, `mkfs.xfs -L swift_vdb1..4`, ล็อกจุด mount ด้วย `chattr +i` และลง UUID ใน `/etc/fstab` | **ผ่าน** — ได้ 4 พาร์ติชัน `/srv/node/vdb1`–`vdb4` ฟอร์แมต XFS พร้อม mount อัตโนมัติ | `swift/evidence/04a-lsblk-before-attach.jpg`, `swift/evidence/04b-volume-attached.png`, `swift/evidence/04c-lsblk-after-mkfs.jpg` |
| **6. ทดสอบ `xattr` ทั้ง 4 อุปกรณ์** | รันลูป `setfattr -n user.swift_test -v 1` และ `getfattr -d` บน `/srv/node/vdb1`–`vdb4` | **ผ่าน** — ผ่านทั้ง 4 อุปกรณ์ (`user.swift_test="1"`) | `swift/evidence/05-xattr-4-devices.png` |
| **7. ทดสอบ Reboot Persistence** | สั่ง `sudo reboot` แล้วกลับเข้าตรวจ `hostname`, `timedatectl`, `/etc/fstab`, `lsblk -f`, `df -h`, `mount` | **ผ่าน** — ชื่อเครื่องและเวลาคงเดิม และ mount ครบทั้ง 4 ก้อน (`5.0G`, `Used 130M`, `Avail 4.9G`, `3%`, `xfs`, `attr2`) | `swift/evidence/06-fstab-and-after-reboot.jpg` |

*(หมายเหตุ: ไฟล์ `swift/evidence/04b-volume-attached.png` และ `swift/evidence/04c-lsblk-after-mkfs.jpg` มีอยู่ใน repo ครบแล้วทั้งคู่)*

### 3.2 ตารางเหตุผลการออกแบบ (Design Rationale)

| รายการที่เลือกใช้ | เหตุผลทางเทคนิค |
| :--- | :--- |
| **ระบบไฟล์ XFS** | รองรับ Extended Attributes (`xattr`) ตามมาตรฐาน OpenStack Swift สำหรับเก็บ Object Metadata บนดิสก์ได้เสถียร |
| **แบ่ง 4 Partitions (`vdb1`–`vdb4`)** | จำลองอุปกรณ์จัดเก็บ 4 ชุดบนดิสก์ 20 GiB เพื่อให้ Swift Ring วางสำเนา `replicas = 3` กระจายข้าม Zone 1–4 ได้จริง |
| **ล็อกโฟลเดอร์ด้วย `chattr +i`** | ป้องกันไม่ให้ Swift เขียนไฟล์ลงบน Root Disk (10 GB) โดยบังเอิญหาก Volume หลุดหรือยังไม่ได้ mount |
| **`UUID` + `noatime,nofail,x-systemd.device-timeout=10s` ใน `/etc/fstab`** | อ้างอิงพาร์ติชันด้วย UUID แทนชื่อ `/dev/vdb*` ที่อาจเปลี่ยน, ลด overhead การเขียน access time, และป้องกัน VM ค้างตอนบูตหากดิสก์ช้า |
| **`chrony` (NTP Time Sync)** | Swift ใช้ Timestamp ในการตัดสินเวอร์ชันข้อมูลและการทำ Replication หากเวลาเครื่องไม่ตรงกันจะเกิดความคลาดเคลื่อนของข้อมูล |
| **SG ปิด `6200–6202`, `873`, `8080`** | ในโหมด SAIO บริการ storage และ proxy สื่อสารกันบน `127.0.0.1` ภายใน `swift01` เอง การไม่เปิดพอร์ตออกภายนอกและเข้า API ผ่าน SSH Tunnel จึงลดความเสี่ยงด้านความปลอดภัย |

### 3.3 หลักฐานรายขั้นของงาน Swift Storage (`Volume → XFS → xattr → Reboot`)
- **วัตถุประสงค์:** พิสูจน์ว่าพื้นที่เก็บข้อมูลของ `swift01` ถูกเตรียมจาก Cinder Volume เปล่า แบ่ง 4 พาร์ติชัน XFS รองรับ `xattr` และ mount กลับมาได้เองหลังรีบูต
- **ขั้นตอน:**
  1. ตรวจสอบดิสก์ก่อนแนบ Volume (`lsblk`) เพื่อยืนยันว่ามีเฉพาะ Root Disk `/dev/vda` (`10G`)
  2. แนบ `swift01-data-20g` (`20GiB`, `Bootable: No`) ที่ `/dev/vdb` แบ่ง GPT 4 พาร์ติชัน และฟอร์แมต XFS เป็น `/srv/node/vdb1`–`vdb4`
  3. ทดสอบเขียน-อ่าน extended attributes (`setfattr` / `getfattr`) ครบทั้ง 4 อุปกรณ์
  4. บันทึก UUID ลง `/etc/fstab` แล้วสั่ง `sudo reboot` กลับมาตรวจ `lsblk -f`, `df -h` และ `mount`
- **รายการรูปภาพประกอบ (`swift/evidence/`):**

| เลขรูป | ชื่อไฟล์ใน Repo | คำบรรยายใต้ภาพและจุดที่พิสูจน์ผล |
| :--- | :--- | :--- |
| **รูปที่ S1** | `swift/evidence/01a-quota-overview.png` | หน้า Quota ของ `grp25` ยืนยันโควตา Instances, vCPU, RAM และ Volume Storage เพียงพอ |
| **รูปที่ S2** | `swift/evidence/02-network-and-sg.png` | กฎ `swift01-sg` แสดงเฉพาะ `TCP 22` และ `ICMP` จากวง `192.168.1.0/24` |
| **รูปที่ S3** | `swift/evidence/01b-swift01-instance.png` | รายการ Instance แสดง `swift01` (`Active`) บน `localnet1` (`192.168.1.180`) |
| **รูปที่ S4** | `swift/evidence/03-hostname-and-ntp.jpg` | ผล `preserve_hostname: true` และ `chrony` ซิงก์เวลากับ `ntp1.bknix.co.th` สำเร็จ |
| **รูปที่ S5** | `swift/evidence/04a-lsblk-before-attach.jpg` | `lsblk` แสดงเฉพาะ `/dev/vda` (`10G`) ก่อนแนบ Data Volume |
| **รูปที่ S6** | `swift/evidence/04b-volume-attached.png` | หน้า Horizon Volumes แสดง `swift01-data-20g` (`20GiB`, `In-use`, `/dev/vdb on swift01`, `Bootable: No`) |
| **รูปที่ S7** | `swift/evidence/04c-lsblk-after-mkfs.jpg` | ผล `mkfs.xfs` และ `lsblk -f` แสดง `vdb1`–`vdb4` (`swift_vdb1`–`4`) mount ที่ `/srv/node/vdb1`–`vdb4` |
| **รูปที่ S8** | `swift/evidence/05-xattr-4-devices.png` | ผล `getfattr -d` แสดง `user.swift_test="1"` ครบทั้ง `/srv/node/vdb1`–`vdb4` |
| **รูปที่ S9** | `swift/evidence/06-fstab-and-after-reboot.jpg` | เนื้อหา `/etc/fstab` (UUID) และผล `lsblk -f`, `df -h` (`5.0G` / `3%`), `mount` (`xfs, attr2`) หลัง `sudo reboot` |

- **เกณฑ์ผ่าน:** ครบทั้ง 4 พาร์ติชัน, `xattr` ผ่านทุกก้อน, และ mount กลับมาอัตโนมัติหลัง `sudo reboot` พร้อมส่งต่อให้คนที่ 2 ตั้งค่า `chown -R swift:swift` และสร้าง Ring

---

## 4. อุปสรรค ปัญหาที่พบ และข้อจำกัด *(สำหรับย้ายไปบทรวมท้ายเล่ม)*

### 4.1 ด้าน Testing & Administration: VM ออกอินเทอร์เน็ตไม่ได้ (`Destination Host Unreachable`) จาก `br-ex` ไม่มี IP/NAT
- **อาการ:** หลังผูก Floating IP `172.24.4.122` ให้ `cs223-test-vm` แล้วรัน `ping 8.8.8.8` พบ `Destination Host Unreachable` (อ้างอิง `evidence/03-vm-validation/08-vm-ping-internet.png`)
- **สาเหตุ:** อินเทอร์เฟซ `br-ex` บน `controller01` เชื่อมอยู่กับ `dummy0` โดยยังไม่มี IP Gateway (`172.24.4.1/24`) และยังไม่มีกฎ `iptables` NAT ส่งต่อแพ็กเก็ตออกทาง `ens3` (อ้างอิง `docs/08-qa-test-cases-and-admin.md`)
- **วิธีแก้:** กำหนด IP `172.24.4.1/24` ให้ `br-ex`, เปิด `ip_forward=1` และเพิ่มกฎ `iptables MASQUERADE` ออกทาง `ens3` จากนั้นทดสอบ `ping -c 4 8.8.8.8` ได้ผล `4 received, 0% packet loss` (อ้างอิง `evidence/03-vm-validation/07-controller-br-ex-nat-floating-ip-ssh.jpg`, `08-vm-ping-internet.png`)
- **บทเรียน:** การสร้าง `ext-net` ใน OpenStack ต้องเตรียม L3 Gateway และ Outbound NAT บนโหนดเครือข่ายควบคู่กัน

### 4.2 ด้าน Swift Infrastructure: สร้าง VM `swift01` ล้มเหลวจาก Nova Volume Timeout 186 วินาที (Cinder ค้าง `downloading`)
- **อาการ:** ระหว่างสร้าง `swift01` โดยให้ระบบสร้าง Boot Volume อัตโนมัติ Cinder ค้างสถานะ `downloading` ที่ Volume ขนาด `20 GiB` จน Nova เกิด timeout ที่ **186 วินาที** *(หมายเหตุ: เหตุการณ์นี้ไม่ได้บันทึกภาพหน้าจอ error ครั้งแรกไว้)*
- **สาเหตุ:** การคัดลอกอิมเมจ OS ลง Cinder Volume ขณะสร้าง VM ใช้เวลานานเกินขีดจำกัดการรอของ Nova
- **วิธีแก้:** สร้าง VM ใหม่โดยตั้ง `Create New Volume = No` (ใช้ Root Disk `10 GB` จาก Flavor `t1.tiny`) แล้วสร้าง Data Volume เปล่าชื่อ `swift01-data-20g` (`20GiB`, `Bootable: No`) แยกต่างหากมาแนบที่ `/dev/vdb` ภายหลัง (อ้างอิง `swift/01-infrastructure-plan-and-handover.md`, `swift/evidence/04b-volume-attached.png`)
- **บทเรียน:** การแยก Root OS Disk ออกจาก Data Volume ลดความเสี่ยง timeout ตอนสร้าง VM และแยกข้อมูล Swift ออกจากระบบปฏิบัติการได้ชัดเจน

### 4.3 สิ่งที่ยังไม่สำเร็จและข้อจำกัด
1. **กฎ NAT ของ `br-ex` เป็นแบบ Runtime:** ค่า IP บน `br-ex` และกฎ `iptables MASQUERADE` บน `controller01` ยังไม่ได้บันทึกถาวรผ่าน Netplan หรือ `iptables-persistent` จึงหายไปได้หากรีบูตเครื่อง `controller01` (อ้างอิง `docs/08-qa-test-cases-and-admin.md`)
2. **บริการ Cinder บนคลัสเตอร์หลัก (Layer 1):** ปิดไว้ (`enable_cinder: false`) ตามขอบเขตของระบบ 2 โหนด จึงข้ามการทดสอบ Boot from Volume / Hot-Plug Volume บนระบบหลัก (อ้างอิง `docs/08-qa-test-cases-and-admin.md`)

---

## 5. เช็กลิสต์ก่อนนำส่งลง `Testing.docx`

1. **ความครบถ้วนของหลักฐาน:** `TC-01`–`TC-16` ครบ **16/16 ผ่าน** (ใช้ภาพจาก `evidence/` 34 รูปในส่วน Core + ไฟล์ที่เกี่ยวข้อง) และงาน Swift Infrastructure & Storage ครบ **9/9 รูป** (`swift/evidence/01a`–`06`)
2. **ความปลอดภัย:** ตรวจสอบทุกภาพแล้ว ไม่มี IP ภายนอก (`172.31.x.x`), Password, Auth Token หรือ Private Key ปรากฏในภาพและข้อความ
3. **การจัดเล่มส่ง:** เรียบเรียงด้วยคำพูดของตนเอง จัดฟอนต์ **TH Sarabun** ทั้งไฟล์ และปรับเลขหัวข้อใหญ่ให้ต่อจากบทติดตั้งของเพื่อนตามโครงรายงานกลุ่ม
