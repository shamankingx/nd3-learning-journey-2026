# 🌐 ND03: Web-Based IoT Monitor & Control Systems
**สรุปองค์ความรู้รายสัปดาห์ (Week 01 – Week 05) และการใช้งาน Git & GitHub**

> เอกสารฉบับนี้จัดทำขึ้นเพื่อรวบรวมและสังเคราะห์เนื้อหาทางเทคนิคจากการเรียนรู้ในรายวิชา **ND03 (KMUTT)** ครอบคลุมตั้งแต่พื้นฐานการเชื่อมต่อฮาร์ดแวร์ผ่านเว็บเบราว์เซอร์ การพัฒนาเว็บแอปพลิเคชันด้วยเครื่องมือสมัยใหม่ ไปจนถึงการจัดการซอร์สโค้ดด้วย Version Control System

---

## 📑 สารบัญ (Table of Contents)
1. [ภาพรวมรายวิชา (Course Overview)](#-ภาพรวมรายวิชา-course-overview)
2. [สรุปเนื้อหาการเรียนรู้ (Week 01 – Week 05)](#-สรุปเนื้อหาการเรียนรู้-week-01--week-05)
   - [Week 01: บทนำสู่ Web-based IoT และสถาปัตยกรรมระบบ](#week-01-บทนำสู่-web-based-iot-และสถาปัตยกรรมระบบ)
   - [Week 02: Browser Hardware APIs และการสื่อสารผ่าน Web Serial](#week-02-browser-hardware-apis-และการสื่อสารผ่าน-web-serial)
   - [Week 03: การสื่อสารไร้สายด้วย Web Bluetooth (BLE)](#week-03-การสื่อสารไร้สายด้วย-web-bluetooth-ble)
   - [Week 04: การพัฒนา Modern Web App ด้วย TypeScript และ Vite](#week-04-การพัฒนา-modern-web-app-ด้วย-typescript-และ-vite)
   - [Week 05: สถาปัตยกรรม Monitor & Control App และโปรโตคอลข้อมูล](#week-05-สถาปัตยกรรม-monitor--control-app-และโปรโตคอลข้อมูล)
3. [สรุปการใช้งาน Git, GitHub และ GitHub Desktop](#-สรุปการใช้งาน-git-github-และ-github-desktop)
4. [แหล่งเรียนรู้และเอกสารอ้างอิง](#-แหล่งเรียนรู้และเอกสารอ้างอิง)

---

## 🎯 ภาพรวมรายวิชา (Course Overview)
การพัฒนาระบบ Internet of Things (IoT) ในยุคปัจจุบันไม่จำเป็นต้องพึ่งพาการติดตั้งซอฟต์แวร์เฉพาะทาง (Native App) บนเครื่องผู้ใช้อีกต่อไป ด้วยความสามารถของ **Modern Web Browsers** ที่รองรับ **Browser Hardware APIs** ทำให้เว็บแอปพลิเคชันสามารถสื่อสารกับบอร์ดไมโครคอนโทรลเลอร์ (เช่น ESP32, Arduino) ได้โดยตรงทั้งแบบมีสายและไร้สาย ลดความซับซ้อนในการติดตั้งและรองรับการทำงานข้ามแพลตฟอร์ม (Cross-Platform)

---

## 📚 สรุปเนื้อหาการเรียนรู้ (Week 01 – Week 05)

### Week 01: บทนำสู่ Web-based IoT และสถาปัตยกรรมระบบ
* **แนวคิดหลัก:** ทำความเข้าใจความแตกต่างระหว่างสถาปัตยกรรม IoT แบบดั้งเดิม (ที่ต้องผ่าน Cloud/Broker เสมอ) กับ **Direct Browser-to-Hardware** ที่เชื่อมต่ออุปกรณ์เข้ากับเบราว์เซอร์โดยตรง (Edge/Local Interaction)
* **ข้อจำกัดและความปลอดภัย (Security Model):**
  * Browser Hardware APIs จำเป็นต้องทำงานภายใต้บริบทที่ปลอดภัย (**Secure Context: `HTTPS`** หรือ `localhost`)
  * ต้องมีการขออนุญาตจากผู้ใช้โดยตรง (**User Gesture / Permission Prompt**) เช่น การคลิกปุ่มเพื่อเลือกพอร์ตหรืออุปกรณ์ ป้องกันไม่ให้เว็บไซต์แอบเข้าถึงฮาร์ดแวร์โดยไม่ได้รับอนุญาต

---

### Week 02: Browser Hardware APIs และการสื่อสารผ่าน Web Serial
* **Web Serial API:** มาตรฐานที่ช่วยให้เว็บแอปพลิเคชันสามารถอ่านและเขียนข้อมูลผ่านพอร์ตอนุกรม (Serial Port / USB-to-UART) ไปยังไมโครคอนโทรลเลอร์ได้โดยตรง
* **กระบวนการทำงาน (Workflow):**
  1. **Request Port:** เรียกใช้ `navigator.serial.requestPort()` เพื่อเปิดหน้าต่างให้ผู้ใช้เลือกอุปกรณ์
  2. **Open Connection:** กำหนดค่าพารามิเตอร์ให้ตรงกับเฟิร์มแวร์ เช่น `baudRate: 115200`
  3. **Read/Write Streams:** จัดการข้อมูลแบบ Asynchronous ผ่าน `ReadableStream` และ `WritableStream` ร่วมกับ `TextDecoderStream` / `TextEncoderStream`
* **ตัวอย่างโค้ดพื้นฐาน:**
  ```typescript
  // ตัวอย่างการขอสิทธิ์และเปิดการเชื่อมต่อ Serial Port
  const port = await navigator.serial.requestPort();
  await port.open({ baudRate: 115200 });
  ```

---

### Week 03: การสื่อสารไร้สายด้วย Web Bluetooth (BLE)
* **Web Bluetooth API:** เปิดโอกาสให้เว็บเบราว์เซอร์เชื่อมต่อกับอุปกรณ์ **Bluetooth Low Energy (BLE)** รอบตัวได้โดยไม่ต้องใช้สายเคเบิล
* **โครงสร้างหลักของ BLE (GATT Architecture):**
  * **Peripheral / Central:** บอร์ดไมโครคอนโทรลเลอร์ทำหน้าที่เป็น Peripheral (ผู้ให้บริการข้อมูล) และเบราว์เซอร์ทำหน้าที่เป็น Central (ผู้ร้องขอและรับข้อมูล)
  * **Services & Characteristics:** ข้อมูลถูกจัดกลุ่มเป็น Services (ระบุด้วย UUID) และภายในประกอบด้วย Characteristics ที่กำหนดสิทธิ์การเข้าถึง เช่น `Read`, `Write`, และ `Notify` (สำหรับรับค่าเซนเซอร์แบบ Real-time)

---

### Week 04: การพัฒนา Modern Web App ด้วย TypeScript และ Vite
* **Vite (Build Tool):** เครื่องมือสำหรับสร้างและรันโปรเจกต์เว็บยุคใหม่ที่มีจุดเด่นเรื่องความรวดเร็วในการเริ่มต้น Development Server และ Hot Module Replacement (HMR)
* **TypeScript (Type Safety):** การนำ TypeScript มาใช้ร่วมกับ Hardware APIs ช่วยลดข้อผิดพลาดขณะเขียนโค้ด (Compile-time Error Checking) โดยเฉพาะการจัดการโครงสร้างข้อมูลที่รับ-ส่งกับฮาร์ดแวร์ และการติดตั้ง Type Definitions (`@types/w3c-web-serial`, `@types/web-bluetooth`)
* **โครงสร้างโปรเจกต์มาตรฐาน:**
  ```text
  my-iot-app/
  ├── index.html          # หน้าหลักของเว็บแอปพลิเคชัน
  ├── package.json        # รายการ Dependencies และ Scripts
  ├── tsconfig.json       # การตั้งค่าคอมไพเลอร์ TypeScript
  └── src/
      ├── main.ts         # จุดเริ่มต้นการทำงาน (Entry Point)
      └── style.css       # การตกแต่งหน้าจอ (UI Styling)
  ```

---

### Week 05: สถาปัตยกรรม Monitor & Control App และโปรโตคอลข้อมูล
* **สถาปัตยกรรมแอปพลิเคชัน (Application Architecture):**
  * **Separation of Concerns:** แยกส่วนการจัดการการเชื่อมต่อฮาร์ดแวร์ (Hardware/Communication Layer) ออกจากส่วนแสดงผลผู้ใช้ (UI Layer) เพื่อให้โค้ดดูแลรักษาง่ายและสามารถสลับช่องทางการสื่อสาร (เช่น เปลี่ยนจาก Serial เป็น BLE) ได้สะดวก
* **การออกแบบโปรโตคอลข้อมูล (Data Framing & Protocol):**
  * ข้อมูลที่ส่งผ่าน Serial หรือ BLE มักมาเป็นก้อนข้อมูลย่อย (Chunks) จึงต้องมีการกำหนดตัวคั่นข้อความ (Delimiter เช่น `\n`) หรือใช้รูปแบบข้อมูลมาตรฐานอย่าง **JSON** (เช่น `{"temp": 28.5, "led": 1}`) เพื่อให้ฝั่งเว็บและฝั่งไมโครคอนโทรลเลอร์แปลงข้อมูล (Parse) ได้อย่างถูกต้องแม่นยำ
* **องค์ประกอบหลักของระบบ Monitor & Control:**
  * **Monitor (การเฝ้าติดตาม):** รับค่าจากเซนเซอร์มาแสดงผลแบบ Real-time (ตัวเลข, เกจวัด, หรือกราฟ)
  * **Control (การสั่งการ):** ส่งคำสั่งจากหน้าเว็บ (ปุ่มกด, สวิตช์, แถบเลื่อน) ไปควบคุม Actuator บนบอร์ด

---

## 🛠️ สรุปการใช้งาน Git, GitHub และ GitHub Desktop
จากการศึกษาคู่มือ *GitHub Hands-On: A Practical Guide for Beginners* สามารถสรุปแนวคิดและขั้นตอนการทำงานหลักได้ดังนี้:

| คำศัพท์ / ขั้นตอน | ความหมายและหน้าที่ในการทำงาน |
| :--- | :--- |
| **Repository (Repo)** | พื้นที่จัดเก็บโปรเจกต์ทั้งหมด รวมถึงไฟล์โค้ด เอกสาร และประวัติการแก้ไขทั้งหมด |
| **Clone** | การคัดลอก Repository จากบน Cloud (GitHub) ลงมาเก็บไว้ทำงานบนเครื่องคอมพิวเตอร์ (Local) |
| **Commit** | การบันทึกการเปลี่ยนแปลงของไฟล์ลงในประวัติของ Local Repository พร้อมข้อความอธิบาย (Commit Message) ที่ชัดเจน |
| **Push** | การอัปโหลดรายการที่ Commit ไว้ในเครื่องขึ้นไปอัปเดตบน Remote Repository (GitHub) |
| **Pull** | การดึงข้อมูลอัปเดตล่าสุดจาก GitHub ลงมาผสานกับไฟล์ในเครื่อง |
| **Branch** | การแตกแขนงการทำงานเพื่อพัฒนาฟีเจอร์ใหม่หรือทดลองแก้ไขโค้ด โดยไม่กระทบกับโค้ดหลัก (`main`) |

### ขั้นตอนการทำงานร่วมกับ GitHub Desktop
1. **สร้างหรือโคลน Repository:** สร้าง Repo ใหม่บน GitHub (ตั้งค่าเป็น `Public`) แล้วเปิดใน GitHub Desktop
2. **แก้ไขและตรวจสอบ (Changes):** เมื่อเพิ่มหรือแก้ไขไฟล์ (เช่น `README.md`) โปรแกรมจะแสดงความแตกต่าง (Diff) ของบรรทัดที่ถูกเพิ่มหรือลบ
3. **บันทึกประวัติ (Commit to main):** พิมพ์สรุปสิ่งที่แก้ไขในช่อง Summary แล้วกดปุ่ม Commit
4. **เผยแพร่ขึ้นคลาวด์ (Push origin):** กดปุ่ม Push เพื่อส่งไฟล์ขึ้นไปยัง GitHub ให้ผู้อื่นและอาจารย์สามารถเข้าชมผลงานได้

---

## 🔗 แหล่งเรียนรู้และเอกสารอ้างอิง
* **คู่มือภาคปฏิบัติ Git & GitHub:** [GitHub Hands-On: A Practical Guide for Beginners](https://github.com/drsanti/github-hands-on)
* **เอกสารประกอบการเรียน ND03:**
  * [Track Index (ND03)](https://github.com/drsanti/kmutt-nd69/blob/main/nd3/README.md)
  * [Documents Index (ND03)](https://github.com/drsanti/kmutt-nd69/blob/main/nd3/docs/README.md)
  * [Course Index (KMUTT ND69)](https://github.com/drsanti/kmutt-nd69/blob/main/README.md)
* **มาตรฐานเว็บที่เกี่ยวข้อง:**
  * [MDN Web Docs: Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)
  * [MDN Web Docs: Web Bluetooth API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)