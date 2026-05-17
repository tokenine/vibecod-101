# Prerequisite: เตรียมเครื่องก่อนเข้าคอร์ส Vibe Coding

> ⚠️ **สำคัญ:** ผู้เรียนต้องทำตามขั้นตอนด้านล่างให้เสร็จ **ก่อนเข้าคอร์ส** เนื่องจากเวลาในห้องเรียนมีจำกัด (2 ชั่วโมง) API Key จะแจกในห้องเรียน แต่ทุกอย่างอื่นต้องพร้อมจากบ้าน

---

## 📋 สิ่งที่ต้องติดตั้งก่อนเข้าคอร์ส

1. [ ] **Node.js** (เวอร์ชัน 20 ขึ้นไป)
2. [ ] **Qwen Code CLI** (ผ่าน npm)
3. [ ] **VS Code** + **Qwen Code Extension**
4. [ ] **PocketBase Binary** (สำหรับ OS ที่ใช้)

---

## 1️⃣ ติดตั้ง Node.js

Qwen Code CLI ต้องการ Node.js เวอร์ชัน 20 ขึ้นไป (แนะนำ 22 LTS)

### 🍎 macOS

**วิธีที่ 1: ใช้ Homebrew (แนะนำ)**
```bash
# ถ้ายังไม่มี Homebrew ให้ติดตั้งก่อน
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# ติดตั้ง Node.js
brew install node@22
```

**วิธีที่ 2: ดาวน์โหลดจากเว็บ**
- ไปที่ [https://nodejs.org/](https://nodejs.org/)
- ดาวน์โหลด **LTS version** (.pkg)
- ดับเบิลคลิกติดตั้งตามขั้นตอน

**ตรวจสอบ:**
```bash
node --version    # ต้องได้ v20.x.x หรือสูงกว่า
npm --version     # ต้องได้ 10.x.x หรือสูงกว่า
```

### 🪟 Windows

**วิธีที่ 1: ดาวน์โหลดจากเว็บ (แนะนำ)**
- ไปที่ [https://nodejs.org/](https://nodejs.org/)
- ดาวน์โหลด **LTS version** (.msi) สำหรับ Windows
- ดับเบิลคลิกติดตั้ง เลือก Next → Next → Finish (ค่า Default ใช้ได้เลย)
- **เปิด Terminal ใหม่** หลังติดตั้งเสร็จ

**วิธีที่ 2: ใช้ Winget**
```powershell
winget install OpenJS.NodeJS.LTS
```

**ตรวจสอบ:**
```powershell
node --version    # ต้องได้ v20.x.x หรือสูงกว่า
npm --version     # ต้องได้ 10.x.x หรือสูงกว่า
```

---

## 2️⃣ ติดตั้ง Qwen Code CLI

Qwen Code CLI คือตัว engine ที่ทำให้ AI สามารถอ่าน เขียน และแก้ไขโค้ดในโปรเจกต์ของเราได้ VS Code Extension จะเชื่อมต่อกับ CLI ตัวนี้

### ติดตั้งผ่าน npm (ใช้ได้ทั้ง macOS / Windows)
```bash
npm install -g @qwen-code/qwen-code@latest
```

### ตรวจสอบการติดตั้ง
```bash
qwen --version
```
ถ้าติดตั้งสำเร็จจะแสดงเวอร์ชันออกมา

---

## 3️⃣ ตั้งค่า Authentication (API Key)

> 🔑 **API Key จะแจกในห้องเรียน** แต่ผู้เรียนต้องรู้ว่าต้องตั้งค่าอย่างไร

### ขั้นตอนที่ 1: สร้างไฟล์ settings.json
สร้างไฟล์ที่ path `~/.qwen/settings.json`

- **macOS / Linux:** `~/.qwen/settings.json` (ใน Home directory)
- **Windows:** `%USERPROFILE%\.qwen\settings.json` (เช่น `C:\Users\ชื่อคุณ\.qwen\settings.json`)

ถ้ายังไม่มีโฟลเดอร์ `.qwen` ให้สร้างขึ้นมาเอง

### ขั้นตอนที่ 2: ใส่เนื้อหาใน settings.json
```json
{
  "modelProviders": {
    "openai": [
      {
        "id": "qwen3.6-plus",
        "name": "qwen3.6-plus",
        "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
        "description": "Qwen3-Coder via Dashscope",
        "envKey": "DASHSCOPE_API_KEY"
      }
    ]
  },
  "env": {
    "DASHSCOPE_API_KEY": "ใส่ API Key ที่ได้ในห้องเรียนที่นี่"
  },
  "security": {
    "auth": {
      "selectedType": "openai"
    }
  },
  "model": {
    "name": "qwen3.6-plus"
  }
}
```

> ⚠️ **สำคัญ:** อย่าลืมแทนที่ `"ใส่ API Key ที่ได้ในห้องเรียนที่นี่"` ด้วย API Key จริงที่ได้รับ

### ขั้นตอนที่ 3: ทดสอบใช้งาน
เปิด Terminal แล้วพิมพ์:
```bash
qwen
```
ถ้าตั้งค่าถูกต้อง จะเข้าสู่โหมดแชทของ Qwen Code ลองพิมพ์ `hello` ดู

พิมพ์ `/exit` หรือ `Ctrl+C` เพื่อออก

---

## 4️⃣ ติดตั้ง VS Code + Qwen Code Extension

### ขั้นตอนที่ 1: ติดตั้ง VS Code
- ดาวน์โหลดจาก [https://code.visualstudio.com/](https://code.visualstudio.com/)
- ติดตั้งให้เรียบร้อย

### ขั้นตอนที่ 2: ติดตั้ง Extension Qwen Code
1. เปิด VS Code
2. ไปที่แท็บ **Extensions** (`Cmd+Shift+X` บน Mac / `Ctrl+Shift+X` บน Windows)
3. ค้นหา **"Qwen Code"**
4. คลิก **Install** ที่ Extension ของ Qwen Code (โดย QwenLM)
5. รอจนติดตั้งเสร็จ → **Reload VS Code**

### ขั้นตอนที่ 3: ทดสอบ Extension
1. เปิดโฟลเดอร์โปรเจกต์ใดก็ได้ใน VS Code
2. คลิกไอคอน **Qwen Code** ที่แถบด้านซ้าย (Activity Bar) หรือใช้ `Cmd+Shift+A` / `Ctrl+Shift+A`
3. ลองพิมพ์ Prompt เช่น `สร้างไฟล์ hello.js ที่พิมพ์ Hello World`
4. ถ้า AI ตอบกลับและสร้างไฟล์ได้ = ใช้งานได้แล้ว ✅

---

## 5️⃣ ดาวน์โหลด PocketBase

PocketBase คือ Backend สำเร็จรูป ที่เราใช้ในคอร์สนี้

- ดาวน์โหลดจาก: [https://pocketbase.io/docs/](https://pocketbase.io/docs/)
- เลือก Binary ให้ตรงกับ OS ที่ใช้:
  - **macOS:** `pocketbase_0.xx.x_darwin_amd64.zip` (Intel) หรือ `darwin_arm64.zip` (Apple Silicon M1/M2/M3)
  - **Windows:** `pocketbase_0.xx.x_windows_amd64.zip`
- แตก_zip แล้วเก็บไว้ที่ไหนก็ได้ที่จำได้ (เช่น Desktop)

---

## ✅ Checklist สรุปก่อนเข้าคอร์ส

- [ ] ติดตั้ง Node.js v20+ สำเร็จ (`node --version` ได้ผลลัพธ์)
- [ ] ติดตั้ง Qwen Code CLI สำเร็จ (`qwen --version` ได้ผลลัพธ์)
- [ ] ตั้งค่า API Key ใน `~/.qwen/settings.json` เรียบร้อย
- [ ] ทดสอบ `qwen` ใน Terminal แล้ว AI ตอบกลับได้
- [ ] ติดตั้ง VS Code + Qwen Code Extension เรียบร้อย
- [ ] ดาวน์โหลด PocketBase Binary ไว้แล้ว
- [ ] **มาเข้าคอร์สตรงเวลา พร้อมรับ API Key ในห้องเรียน!**

---

> 💡 **ปัญหาที่พบบ่อย:**
> - ถ้า `qwen` command หาไม่เจอ → ลองปิด Terminal แล้วเปิดใหม่ หรือรัน `hash -r`
> - ถ้า Extension ใน VS Code ไม่เชื่อมต่อ → ตรวจสอบว่า `qwen` CLI ทำงานได้ก่อน แล้ว Restart VS Code
> - ถ้า API Key ใช้ไม่ได้ → ตรวจสอบว่าใส่ถูกต้องครบ ไม่มีเว้นวรรคเกิน และตั้งค่า `selectedType` เป็น `"openai"`
