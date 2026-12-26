
# รายงานผลการปฏิบัติการ: Let's Collab (Multi-User SSH on WSL2)

## 1. วัตถุประสงค์

จำลองเซิร์ฟเวอร์ Linux (Ubuntu 22.04 บน WSL2) เพื่อให้สมาชิกในกลุ่มจำนวน 4 คน สามารถเชื่อมต่อผ่านโปรโตคอล SSH เข้ามายังเครื่องเซิร์ฟเวอร์เดียวกันพร้อมกันได้ โดยใช้โปรแกรมไคลเอนต์ที่แตกต่างกัน และตรวจสอบผลลัพธ์ด้วยคำสั่ง `who -u`

---

## 2. ข้อมูลระบบและการตั้งค่า (Server Configuration)

* **Host OS:** Windows 11
* **Guest OS:** Ubuntu 22.04 LTS (WSL2)
* **Host / Server IP:** `192.168.1.146`
* **Network Mode:** `mirrored` (ตั้งค่าผ่านไฟล์ `%USERPROFILE%\.wslconfig`)
* **SSH Service:** `openssh-server` (`sshd` / `ssh.service`)
* **SSH Port:** `2222` (เปิดรับการเชื่อมต่อทั้ง IPv4 `0.0.0.0:2222` และ IPv6 `[::]:2222`)
* **Windows Firewall:** สร้างกฎ Inbound Rule ชื่อ `WSL SSH Lab 2222` อนุญาต TCP Port `2222`
* **บัญชีผู้ใช้ (User Accounts):**
  1. `watsapol` (บัญชีหลักของเครื่องเซิร์ฟเวอร์)
  2. `vayu`
  3. `keerati`
  4. `sirawit`

---

## 3. สรุปขั้นตอนการดำเนินการ

### 3.1 ตั้งค่าเครือข่าย WSL2 เป็นโหมด Mirrored

สร้างไฟล์ `.wslconfig` ในโฟลเดอร์ผู้ใช้ Windows (`C:\Users\Acer\.wslconfig`):

```ini
[wsl2]
networkingMode=mirrored
```

*(พื้นที่สำหรับแทรกรูปภาพ: การสร้างและตรวจสอบไฟล์ `.wslconfig` และคำสั่ง `ip -br a`)*

### 3.2 ติดตั้ง SSH Server และสร้างบัญชีผู้ใช้

```bash
sudo apt update && sudo apt install -y openssh-server
sudo adduser vayu
sudo adduser keerati
sudo adduser sirawit
```

*(พื้นที่สำหรับแทรกรูปภาพ: การติดตั้ง `openssh-server` และการสร้างบัญชีผู้ใช้ทั้ง 4 บัญชี)*

### 3.3 ตั้งค่าพอร์ต SSH และเปิดใช้งานรหัสผ่าน

```bash
sudo sed -i 's/^#\?Port .*/Port 2222/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PasswordAuthentication .*/PasswordAuthentication yes/' /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl enable --now ssh && sudo systemctl restart ssh
ss -tlnp | grep 2222
```

*(พื้นที่สำหรับแทรกรูปภาพ: ผลลัพธ์ `ss -tlnp | grep 2222` แสดงสถานะ `LISTEN`)*

### 3.4 เปิดไฟร์วอลล์ฝั่ง Windows (PowerShell Admin)

```powershell
New-NetFirewallRule -DisplayName "WSL SSH Lab 2222" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 2222
```

*(พื้นที่สำหรับแทรกรูปภาพ: ผลการสร้างกฎ Windows Firewall)*

---

## 4. วิธีการเชื่อมต่อของสมาชิก (SSH Clients)

* **Termius:** Address `192.168.1.146`, Port `2222`
  ![Termius](./images/termius_vayu.jpg)
* **PowerShell:** `ssh sirawit@192.168.1.146 -p 2222`
  ![Powershell](./images/powershell_peem.jpg)
* **PuTTY:** Host Name `192.168.1.146`, Port `2222`, Connection type `SSH` (หรือผ่าน CLI: `putty.exe -ssh keerati@192.168.1.146 -P 2222`)
  ![putty](./images/putty.jpg)
  ![putty](./images/putty_cs.jpg)
* **Command Prompt:** `ssh watsapol@192.168.1.146 -p 2222`
  ![cmd](./images/server.jpg)

---

## 5. ผลการตรวจสอบเซสชันด้วยคำสั่ง `who -u`

จากการทดสอบให้ผู้ใช้ทั้ง 4 บัญชีเชื่อมต่อเข้าสู่เซิร์ฟเวอร์พร้อมกัน พบผลลัพธ์ดังนี้:

| Username | Terminal (TTY) | เวลาที่ล็อกอิน | Idle | PID | IP ต้นทาง / ช่องทาง |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `watsapol` | `pts/1` | 2026-12-26 16:59 | 00:14 | 540 | Local (Host WSL2) |
| `keerati` | `pts/2` | 2026-12-26 17:13 | `.` | 1734 | `192.168.1.104` |
| `vayu` | `pts/3` | 2026-12-26 17:12 | 00:01 | 1677 | `192.168.1.172` |
| `sirawit` | `pts/4` | 2026-12-26 17:13 | `.` | 1801 | `192.168.1.175` |

### ผลลัพธ์จาก Terminal จริง

![who](./images/who.jpg)

*(พื้นที่สำหรับแทรกรูปภาพ: ผลลัพธ์คำสั่ง `who -u` ที่แสดงผู้ใช้ครบทั้ง 4 คน)*

---
## รายชื่อสมาชิกในกลุ่ม pok 9

| No | Fullname | Student ID | Github Page |
| --- | --- | --- | --- |
| 1 | นายวัศพล ปิ่นเกริกกริช | 6630200527 | [Lets-collab](https://watsapol-pinkrekkrij-art.github.io/Lets-collab)|
| 2 | นายวายุ แก้วเอี่ยม | 6630200543 | [Lets-collab](https://VayuKX.github.io/Lets-collab)|
| 3 | นายกีรติ สำเริง | 6630200063 | [Lets-collab](https://ppruckkkk.github.io/Lets-collab) |
| 4 | นายสิรวิชญ์ ตาทิพย์ | 6630200632 | [Lets-collab](https://Sirawit17766.github.io/Lets-collab) |
