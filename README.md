<p align="center">
  <img src="./.github/assets/banner.webp" alt="mePDF Studio Banner" width="100%" />
</p>
<div align="center">
  <img src="./.github/assets/icon.png" alt="mePDF Studio Icon" width="84" height="84" />
  <h1>mePDF Studio</h1>
  <p><strong>Professional Client-Side PDF Engineering & Document Cockpit</strong></p>
  <p>สตูดิโอวิศวกรรมเอกสาร PDF ค็อกพิทจัดการหน้า บีบอัด และฉีด OCR ในเครื่อง</p>
  <p>
    [![Status](https://img.shields.io/badge/Status-Active%20v1.0.4-10b981?style=for-the-badge)](https://mecrafts.vercel.app/mepdf/)
    <a href="https://mecrafts.vercel.app/mepdf/"><img src="https://img.shields.io/badge/Web%20Studio-Open%20App-6366f1?style=for-the-badge&logo=vercel&logoColor=white" alt="Web Studio" /></a>
    <a href="https://github.com/methastrategy/meCraft"><img src="https://img.shields.io/badge/Portal-methastrategy%2FmeCraft-0f172a?style=for-the-badge&logo=github" alt="Portal" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-eab308?style=for-the-badge" alt="MIT License" /></a>
  </p>
</div>

> **Active Production Studio:** Available on Web ([https://mecrafts.vercel.app/mepdf/](https://mecrafts.vercel.app/mepdf/)) and Windows (`mepdf.exe` via [meApp Releases](https://github.com/methastrategy/meCraft/releases)).

---

## 📌 Overview

Merge, split, visual page cockpit, lossless & scanned compression, AES-256 encryption, and searchable OCR text injection.

รวม/แยก PDF, ค็อกพิทหน้าเพจแบบ Visual, บีบอัดแบบไม่สูญเสียคุณภาพ, เข้ารหัส AES-256 และฉีด OCR Text เพื่อค้นหา

### ✨ Capabilities

| English | ภาษาไทย |
| :--- | :--- |
| 4-Point Deskew & Local Otsu Binarization | ปรับระนาบ 4-Point Deskew & ลบเงา Otsu ท้องถิ่น |
| Lossless Deflate & Scanned PDF Compression | บีบอัดเอกสาร Lossless Deflate สูงสุด 90% |
| Client-Side Searchable OCR Text Injection | ฝังข้อความ OCR ค้นหาคำได้ในเครื่อง 100% |
| AES-256 Bank-Grade Encryption & Sanitization | เข้ารหัสความปลอดภัยระดับธนาคาร AES-256 |
| Visual Page Cockpit: Drag, Split, Merge | จัดระเบียบหน้า ลากสลับ/แยก/รวมไฟล์อิสระ |

- **Supported Formats:** `PDF` · `TIFF` · `PNG` · `JPG` · `TXT`
- **Privacy Standard:** 100% In-Device RAM Execution — zero cloud uploads, zero telemetry.
- **Source repository:** [mePdf](https://github.com/methastrategy/mePdf).

---

## 🛠️ Build & Development

This repository includes the shared workspace packages. Install dependencies from the repository root:

```bash
git clone https://github.com/methastrategy/mePdf.git
cd mePdf
npm install

# Run Web Dev Server
npm run dev

# Typecheck
npm run typecheck
```

---

## 📄 License

Licensed under the **[MIT License](LICENSE)** — Copyright (c) 2026 Metha / methastrategy.
