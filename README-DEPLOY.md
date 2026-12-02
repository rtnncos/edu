# คู่มือนำ GAS Web App ขึ้น GitHub Pages / Netlify

## ไฟล์ในชุดนี้
| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `index.html` | หน้าห่อ iframe เต็มจอ + Loading Screen (อัปโหลดขึ้น GitHub/Netlify) |
| `netlify.toml` หรือ `_headers` | Security Headers / Caching ของ Netlify (เลือกอย่างใดอย่างหนึ่ง) |
| `Code.gs` | โค้ดฝั่ง Apps Script (วางในโปรเจกต์ GAS ไม่ต้องอัปโหลดขึ้นโฮสต์) |

---

## 1) ฝั่ง Google Apps Script

1. เปิดโปรเจกต์ GAS → แก้ `doGet()` ให้มี `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` (ดู `Code.gs`)
2. **Deploy → Manage deployments → Edit (ไอคอนดินสอ) → Version: New version → Deploy**
   - Execute as: **Me**
   - Who has access: **Anyone** (ถ้าเลือก "Anyone with Google account" ผู้ใช้จะถูกบังคับล็อกอิน และบางกรณีล็อกอินใน iframe ไม่ผ่าน)
3. URL ลงท้าย `/exec` ต้องตรงกับที่ใส่ใน `index.html` ทุกครั้งที่ Deploy เป็น "New deployment" URL จะเปลี่ยน แต่ถ้า "Manage deployments → New version" URL จะคงเดิม
4. ในไฟล์ HTML ของ GAS เอง ให้ใช้ `height: 100%` / `100dvh` แทนการกำหนดความสูงตายตัว และหลีกเลี่ยง `window.top.location` / `target="_top"` เพราะจะเด้งออกจากโดเมนของคุณ

### เรื่องแถบเตือนด้านบนของ GAS
แถบ *"This application was created by another user, not by Google"* ถูกแสดงโดย Google เองภายในหน้า GAS **ไม่มีคำสั่งใน `Code.gs` ที่ปิดได้** และฝั่ง `index.html` ก็แก้ DOM ในโดเมนอื่นไม่ได้ (Same-Origin Policy) ทางเลือกที่ใช้ได้จริง:

- **ครอปด้วย CSS (วิธีที่ใช้บ่อย):** ใน `index.html` ตั้ง `CROP_BANNER_PX = 40` iframe จะถูกเลื่อนขึ้นและส่วนแบนเนอร์ถูกซ่อนด้วย `overflow: hidden` — ต้องทดสอบบนอุปกรณ์จริง เพราะถ้าแถบไม่ปรากฏ เนื้อหาด้านบน 40px ของแอปจะถูกตัด (แนะนำเว้นระยะบนในแอป GAS ไว้ด้วย) และความสูงแถบอาจต่างกันเล็กน้อยตามอุปกรณ์/ภาษา
- **ใช้บัญชี Google Workspace (องค์กร):** ผู้ใช้ภายในโดเมนองค์กรเดียวกันมักไม่เห็นแบนเนอร์นี้

---

## 2) อัปโหลดขึ้น GitHub Pages

1. สร้าง Repository ใหม่ที่ GitHub (เช่น `school-portal`) → Public
2. กด **Add file → Upload files** อัปโหลด `index.html` (ไม่จำเป็นต้องอัปโหลด `_headers`/`netlify.toml`/`Code.gs` ไปที่ GitHub Pages เพราะไม่รองรับ custom headers) → **Commit changes**
3. ไปที่ **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** / folder **/(root)** → **Save**
4. รอ 1–3 นาที จะได้ลิงก์ `https://<username>.github.io/<repo>/`
5. (ถ้ามีโดเมนของตัวเอง) Settings → Pages → Custom domain แล้วตั้งค่า DNS ตามที่ GitHub แจ้ง และติ๊ก **Enforce HTTPS**

## 3) เชื่อมต่อ Netlify

**วิธีง่ายสุด (ลากวาง):**
1. เข้า app.netlify.com → **Add new site → Deploy manually**
2. ลากโฟลเดอร์ที่มี `index.html` และ `netlify.toml` (หรือ `_headers`) วางลงไป

**วิธีเชื่อมกับ GitHub (อัปเดตอัตโนมัติ):**
1. **Add new site → Import an existing project → GitHub** เลือก Repository
2. Build command: เว้นว่าง · Publish directory: `.` → **Deploy**
3. ใส่ไฟล์ `netlify.toml` (หรือ `_headers`) ลงใน Repository ด้วย — เลือกใช้เพียงอย่างเดียว
4. เปลี่ยนชื่อไซต์: **Site configuration → Change site name** หรือเพิ่มโดเมนที่ **Domain management**

---

## 4) ข้อควรทราบ / แก้ปัญหา

- **หน้าขาวหลังโหลดเสร็จ:** ตรวจว่า Deploy GAS เป็น *Anyone* และใส่ `ALLOWALL` แล้ว และ Deploy เป็น New version แล้ว
- **LINE:** ลิงก์ที่แชร์ใน LINE สามารถต่อท้าย `?openExternalBrowser=1` เพื่อให้เปิดใน Chrome/Safari แทน WebView ของ LINE (กรณีฟีเจอร์กล้อง/ไมค์/ล็อกอินมีปัญหา)
- **กล้อง/ไมค์/ตำแหน่ง:** `allow=` ใน iframe และ `Permissions-Policy` ใน Netlify อนุญาตให้แล้ว แต่ sandbox ของ GAS อาจจำกัดบางฟีเจอร์ (เช่น กล้องใน iOS WebView) และ In-App Browser บางตัวไม่รองรับเลย
- **ล็อกอิน Google ไม่ผ่านใน iframe:** Google ไม่อนุญาตหน้า Sign-in ใน iframe/WebView — ควรตั้ง GAS เป็น *Anyone* และไม่บังคับล็อกอิน
- **แก้ไฟล์แล้วไม่อัปเดต:** ล้างแคชเบราว์เซอร์ หรือเพิ่ม `?v=2` ท้าย URL ทดสอบ
- **ปรับ CSP:** หากเพิ่มสคริปต์/ภาพจากโดเมนอื่นใน `index.html` ต้องเพิ่มโดเมนนั้นใน `Content-Security-Policy` ด้วย
