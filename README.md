# Bluewolfchain: เว็บหลักของเชน BWSC

เว็บหลักของเชน Bluewolfchain (BWSC, Program VM, chain id 41234)
- **หน้าแรก (landing page):** นำเสนอเชน: เขียนคอนแทรคด้วย JavaScript (ตัวอย่างโค้ด), block ทุก 2 วินาที, สถานะสด, ความสามารถของเชน, สรุปแอปบนเชนตามหมวด, ขั้นตอนสร้างแอป, ค่า network + ปุ่มเพิ่มเชนลงกระเป๋า
- **Docs (`#/docs`):** คู่มือแบบ Vercel docs (ธีมดำ): ใช้งานเชน, เขียนโปรแกรม, สร้างแอปที่ใช้เชน, HTTP API
- **ราคา BWSC ที่หัวเว็บ:** ใต้ชื่อเชน เช่น `BWSC $0.0003024` คำนวณจากพูล BWSC / USDT ใน BwscDex ตอนนั้น (`prices.unit` ใน `settings/config.js`) ไม่มีการพิมพ์ราคาเอง · อ่านครั้งเดียวใช้ร่วมทุกหน้า อัปเดตทุก 30 วินาทีและหลังมีการ swap · ถ้ายังไม่มีพูลหรือพูลว่าง จะไม่แสดง · โค้ดที่ `src/project/chain/coinPrice.js`
- **โลโก้:** จากชุด Blue Wolf logo kit อยู่ใน `public/`
  - `logo.svg`: โลโก้หมาป่า ใช้ที่หัวเว็บและเป็นป้ายของเชน BWSC
  - `brand/logo-horizontal-on-dark.svg` (และ `-on-light`): โลโก้แนวนอน ใช้ที่ท้ายเว็บ
  - `coins/bwsc.svg`: โลโก้เหรียญ BWSC (ใช้กับ wBWSC และ BWSC บน BSC ด้วย)
  - `favicon.svg`, `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`: ไอคอนแท็บ / หน้าจอโทรศัพท์
  - `logo-512.png`: ไอคอนที่กระเป๋าเห็นตอนเชื่อม (Reown)
  - `og-image.png`: ภาพตัวอย่างเวลาแชร์ลิงก์
  - ตั้งโลโก้เหรียญอื่นได้ที่ `settings/config.js` → `tokens[].logo` (เช่น `"/coins/usdt.svg"`); เหรียญที่ไม่มีโลโก้จะแสดงตัวอักษรแรกแทน · โลโก้เหรียญหลักอยู่ที่ `hub.native.logo`, โลโก้เชนที่ `hub.logo` / `chains[].logo`
- **ดีไซน์:** ไม่ใช้ emoji หรือสัญลักษณ์ตัวอักษร (ใช้ไอคอนเส้น SVG ของเว็บเอง `src/project/ui/icons.js`), พื้นหลังขยับช้า ๆ, เส้นแสงวิ่งตามขอบ, บล็อกโค้ดมีสีไวยากรณ์ + เลขบรรทัด + ปุ่ม Copy (`src/project/ui/code.js`), ฟอนต์ Inter + JetBrains Mono · ผู้ใช้ที่ตั้งค่า "ลดการเคลื่อนไหว" จะไม่เห็นภาพเคลื่อนไหว
- **แอปบนเชน:** **Swap, Bridge, Stake**
- ทุกอย่างทำงานกับโปรแกรมบนเชนตรง ๆ ไม่มีข้อมูลสมมติ
- ข้อความในหน้าเว็บเป็นภาษาอังกฤษทั้งหมด

| หน้า | ทำอะไร | ใช้โปรแกรม |
| --- | --- | --- |
| Home (`#/`) | Landing page ของเชน: hero + โค้ดตัวอย่าง (counter.js), สถานะเชนสด (block ล่าสุด, เวลา block, base fee, chain id), ความสามารถ 8 ข้อ, ขั้นตอนสร้างแอป + โค้ด (tip-jar.js, app.js), สรุปแอปตามหมวด (ไม่แสดงรายการแอป), ค่า network / เพิ่มเชนลงกระเป๋า | node (อ่าน 1 ครั้ง) |
| **Docs** (`#/docs?p=…`) | 22 หน้าใน 5 กลุ่ม: Getting started · Using the apps · Programs · Build apps · Reference · แถบซ้ายค้นหาได้, สารบัญด้านขวา, Previous / Next, บนมือถือเป็นเมนูพับ · ค่า RPC / chain id / สัญลักษณ์เหรียญ เติมจาก `settings/config.js` ให้เอง · แก้เนื้อหาที่ `src/project/ui/docs-content.js` | — |
| **Apps** (`#/apps`) | ไดเรกทอรีแอพทั้งหมดของเชน: เครื่องมือของเชน (Official) + แอพ/เกม/โปรเจคจาก `settings/config.js` → `directory` · ค้นหา (ชื่อ คำอธิบาย แท็ก), หมวดหมู่พร้อมจำนวน, เรียง Featured / Newest / A–Z, แสดงทีละ 24 · การ์ดมี badge (Core / Audited / Low-Medium-High risk / Beta / New / Coming soon) และสีตามหมวด, กรองตาม badge ได้ · กดการ์ดเข้า**หน้าแอพ** `#/app?id=…` (ภาพปก, โลโก้, รายละเอียดเต็ม, ภาพหน้าจอ, คำอธิบาย badge + ลิงก์รายงาน audit, ลิงก์โซเชียล, โปรแกรมบนเชน, ปุ่ม Open, แอพหมวดเดียวกัน) · ลิงก์ตรงหมวดได้ `#/apps?c=games` · ปุ่มค้นหาที่หัวเว็บ (หรือกด `/` , Ctrl/⌘ K) ค้นได้จากทุกหน้า · **แก้รายละเอียดแอพในตัว** (swap, limit, pool, bridge, stake, send, explorer) ที่ `directory.builtIn.<id>`: name, category, description, about, logo, cover, screenshots, developer, links, tags, risk, audit, addedAt, status, featured, `hidden: true` = ซ่อน (ป้าย Core, หน้า และโปรแกรมคงเดิม) | — |
| **Swap** (`#/swap`) | แลกเหรียญทุกคู่ หาเส้นทางหลายทอด (สูงสุด 3 คู่) · พิมพ์ได้ทั้งช่อง "You pay" (exact in) และ "You get" (exact out) · ปุ่มเฟือง: slippage (ตัวเลือก + ใส่เอง) และ deadline จำไว้ในเบราว์เซอร์ · เตือน price impact ตั้งแต่ 5% และต้องกดยืนยันตั้งแต่ 15% · wrap / unwrap BWSC ↔ wBWSC 1:1 · **ค่าแก๊สฟรีตอนซื้อ BWSC:** กระเป๋าที่มี BWSC น้อยกว่า 5 แลก USDT → BWSC ตั้งแต่ 1 USDT ขึ้นไป (คู่ตรง) relayer จ่ายแก๊สทั้ง approve และ swap ให้ (`bridgeSigner.gasSponsor`, `src/project/chain/gasSponsor.js`, `bridge-signer/src/sponsor.mjs`) | BwscDex v2 (+ WBWSC) + bridge-signer |
| Pool (`#/pool`) | รายการคู่ (ค้นหา / ตัวกรอง "My positions" / แสดงทีละ 20), ฝาก / ถอนสภาพคล่อง (เลือกได้ว่าใช้ BWSC หรือ wBWSC), owner สร้างคู่ใหม่ | BwscDex |
| **Bridge** (`#/bridge`) | ย้ายเหรียญระหว่าง BWSC กับทุกเชนใน `chains` (เริ่มที่ BSC) · เลือก From / To ได้ทุกเชน, รายการ "Chains and coins" แสดงทุกเชนทุกเหรียญพร้อมสถานะ, **เหรียญเข้าเองไม่ต้องกดเคลม** (relayer ใน bridge-signer จ่าย gas ให้ และให้ gas drop กับกระเป๋าใหม่), รายการ "On the way" แยกตามเชน · เพิ่มเชนหรือเหรียญได้จากค่าตั้ง ไม่ต้องแก้โค้ด | BwscBridge + BwscBridgeEvm + bridge-signer |
| **Limit orders** (`#/limit`) | ตั้งออเดอร์เหรียญแลกเหรียญในราคาที่ตั้งเอง (native + token ที่ owner อนุญาต) · เลือก "You get / You pay" จากรายการเหรียญที่ค้นหาได้ · ออเดอร์เรียงเรทดีสุด → แย่สุด (หรือใหญ่สุด / ใหม่สุด) ทีละ 20 พร้อมเทียบราคา Swap · "All markets" ค้นหา/เรียง/แสดงเพิ่ม · ซื้อบางส่วนได้ · **ทุกออเดอร์แสดงแอดเดรสผู้ขาย** กดแอดเดรสหรือวางแอดเดรสในช่อง Seller เพื่อดูเฉพาะออเดอร์ของคนนั้น (ทุกตลาด) · ลิงก์ตรง `#/limit?seller=0x…` (ปุ่ม "Copy my link" ในแท็บ My orders ส่งให้เพื่อนซื้อออเดอร์ของเราได้) · หน้าต่างซื้อแสดงแอดเดรสผู้ขายเต็ม · ออเดอร์ของฉัน + ยกเลิก · แท็บ Owner: เพิ่ม/ปิดเหรียญ, ค่าธรรมเนียมรายเหรียญ, ถอนค่าธรรมเนียม | BwscLimit |
| **Multi transfer** (`#/send`) | ส่ง BWSC หรือ token ให้หลายกระเป๋าในครั้งเดียว · วางรายการ / พิมพ์ / อัปโหลด CSV (บรรทัดละ `address, amount`) · ตรวจทุกบรรทัดระหว่างพิมพ์ บอกบรรทัดที่ผิดตามเลขบรรทัด · กระเป๋าซ้ำรวมเป็นบรรทัดเดียวได้ (Merge) · โหมด "Same amount for everyone" ใส่แค่แอดเดรส · สรุปจำนวนกระเป๋า, ยอดรวม, จำนวนธุรกรรม, ค่า gas โดยประมาณ, ยอดคงเหลือหลังส่ง · รายการยาวแบ่งเป็นธุรกรรมละ 200 กระเป๋าให้เอง ถ้าหยุดกลางทาง ธุรกรรมที่ส่งแล้วถูกทำเครื่องหมายพร้อมลิงก์ explorer แล้วกดส่งเฉพาะที่เหลือได้ · token อนุมัติยอดรวมครั้งเดียว · เมนูบนจอใหญ่ (Send), บนมือถืออยู่ใน Apps / ค้นหา | BwscMultiSend |
| **Stake** (`#/stake`) | ฝากเหรียญรับรางวัลทุกวินาที ผสมได้ทุกแบบ (native↔token) · ค้นหา / ตัวกรอง / แสดงทีละ 12 · owner สร้าง pool และเติมรางวัลจากหน้านี้ได้ | BwscStaking |

## เชื่อมกระเป๋า (Reown)

ปุ่ม Connect wallet เปิดหน้าต่างของ **Reown AppKit** (WalletConnect) อย่างเดียว เว็บขอให้กระเป๋า**เซ็น**เท่านั้น ไม่เคยเห็น key
- บน BWSC: เซ็นข้อความ EIP-712 (`eth_signTypedData_v4`) ทุกธุรกรรมของโปรแกรม
- ขั้นของ bridge ที่อยู่บน BSC: กระเป๋าเซ็นธุรกรรมของ BSC เอง
- กระเป๋าที่ใช้ได้: กระเป๋าใน browser (MetaMask, Rabby, OKX …) และกระเป๋ามือถือผ่าน QR / WalletConnect
- ปิด login ด้วย email / social, swap และ on-ramp ในหน้าต่างไว้
- **ไม่ต้องเพิ่มหรือสลับไปเชน BWSC:** node ใช้รูปแบบลายเซ็นเวอร์ชัน 2 (domain `Bluewolfchain` v2 ไม่มี chainId) กระเป๋าเลยเซ็นได้จากเชนไหนก็ได้ที่เปิดอยู่ เว็บใส่เชนนั้นเป็น `signedOnChainId` ให้เอง
  - ถ้า node เปลี่ยนรูปแบบลายเซ็นอีก ต้องแก้ `vendor/bwscbox/src/typedData.js` ให้ตรงกับ `src/crypto/signature.js` ของ node ทุกตัวอักษร

**ตั้งค่า (ครั้งเดียว)**
1. สมัครที่ https://dashboard.reown.com → สร้าง project (AppKit) → ก้อป **Project ID**
2. ใส่ใน `settings/config.js` → `wallet.reownProjectId` (ไม่ใช่ความลับ)
3. ใน dashboard ของ Reown เพิ่มโดเมนเว็บ (`app.siteUrl`) ใน allowed domains
   - ระหว่างพัฒนาให้เพิ่ม `localhost` ด้วย
   - ถ้าไม่เพิ่ม กระเป๋าจะเชื่อมไม่ได้

ถ้ายังไม่ใส่ Project ID เว็บจะขึ้น "Setup is not finished" และบอกว่าขาดอะไร

## แอดเดรสทางการ (Official addresses)

ที่ใช้จริงตอนนี้ (ต้นทางคือ `settings/config.js`) หน้าเว็บ **Docs → Official addresses** (`#/docs?p=addresses`) สร้างตารางนี้จาก config เอง ถ้าเปลี่ยนแอดเดรสให้แก้ที่ config ที่เดียว แล้วอัปเดตตารางนี้ตาม

**Bluewolfchain (chain id 41234)**

| อะไร | แอดเดรส |
| --- | --- |
| BwscDex (Swap / Pools) | `0x49e79ee25dcd834fc4b32317604e702760992422` |
| BwscStaking (Stake) | `0xd76511e694ac1db3feb6e77b2f7461b81f1bb08a` |
| BwscLimit (Limit orders) | `0xc1dfaf06b56fb3b38f13ece2e93cb07904475b1c` |
| BwscMultiSend (Multi transfer) | `0x3d64a25123ebd98d93f9516c980328691d287b20` |
| BwscBridge (bridge hub) | `0xb07a7035f9425d1a5ad897b9f5d6fa45f4a7d77e` |
| USDT | `0xf49205a9bdc40d66586e373b7f5ce4b3456c513d` |
| wBWSC | `0x93ade50b1d98ad2f8706e19cf5582411d8de62ca` |
| BWSC (เหรียญหลัก) | ไม่มีแอดเดรส (ในโปรแกรมใช้ `0x000…0`) |

**BNB Smart Chain (chain id 56)**

| อะไร | แอดเดรส |
| --- | --- |
| BwscBridgeEvm (bridge, ไม่มี proxy) | `0x3Ab66D165E258D0C4cFEd03B29973a74d8725DB4` |
| BWSC (BEP-20) | `0xB4C486d1f06b54BFCd83C7e11cab93969B627785` |
| BSC-USD (USDT) | `0x55d398326f99059fF775485246999027B3197955` |

**กระเป๋า:** owner ของ bridge ทั้ง 2 ฝั่ง `0x8958e4f05d6D49D14B959f0500a1f01a900B1BfD` · bridge signer `0x5BECab804704E0e85E378478Ff52471f3f1b05A0`

**เลิกใช้แล้ว ห้ามใช้:** hub `0x5796f31a4196599ae3d93ce08b21977062083591` · bridge BSC (proxy) `0x3Bb85299a595c9B80F7dA1777a26A1dDF0105e45` · BWSC BEP-20 `0x251DbFdb9Eee5Ff3f90B337DcB8fc84E566830a5`

## เหรียญ

| เหรียญ | เชน |
| --- | --- |
| BWSC (native) | BWSC |
| wBWSC | BWSC |
| USDT | BWSC |
| USDT (BSC-USD) | BSC |
| BWSC (BEP-20) | BSC |

## โครงโปรเจกต์

```
bwsc-swap/
├── settings/
│   └── config.js          ⚙️  ไฟล์ตั้งค่าไฟล์เดียว: แอป, เชน, แอดเดรสโปรแกรม, เหรียญ, slippage, URL ของ signer
├── src/                   แอป (Vite + vanilla JS + Tailwind v4 + bwscbox + Reown AppKit)
├── public/  index.html  vendor/bwscbox
├── bridge-signer/         บริการเซ็นยอด + ส่งเหรียญอัตโนมัติ (relayer) ของ bridge (รันบนเซิร์ฟเวอร์ของคุณ ไม่ใช่ส่วนของเว็บ) อ่าน settings/config.js เหมือนกัน
└── deploy-kit/            🗑️ ลบได้: โปรแกรมให้ก้อปไปดีพลอยเอง + โค้ดชั่วคราว (เทส, เชนจำลอง)
```

**ใช้งาน 3 ขั้น**
1. **ดีพลอยเอง:** ทำตาม `deploy-kit/README.md` (BWSC ผ่าน explorer, BSC ผ่าน Remix) ทุกไฟล์พร้อมก้อปวาง ไม่มีอะไรดีพลอยอัตโนมัติ
2. **ใส่แอดเดรส + Reown Project ID:** ใน `settings/config.js` (ดู `settings/README.md`)
3. **รันเว็บ:**
   ```bash
   npm install
   npm run dev        # http://localhost:5173
   npm run build      # → dist/
   ```

ดีพลอยเสร็จแล้วลบ `deploy-kit/` ได้ทั้งโฟลเดอร์ เว็บไม่ได้ import อะไรจากในนั้น และ `npm run build` ยังผ่าน

## รองรับของจำนวนมาก

- **คู่เทรด:** ทุกคู่อยู่ในโปรแกรม BwscDex ตัวเดียว คู่ใหม่ไม่ต้องดีพลอยและไม่ต้องแก้เว็บ
  - เพิ่มได้จากหน้า Pool → New pair (หรือ `createPair` ใน explorer)
  - วางแอดเดรส token ใหม่ในช่องค้นหาได้เลย เว็บอ่านชื่อและทศนิยมจากเชน
  - เว็บอ่านคู่ทีละ 100 คู่ต่อ 1 RPC call
- **pool stake:** สร้างได้ไม่จำกัดจากหน้า Stake → New pool (หรือ `createPool`) เว็บอ่านทีละหน้าแบบเดียวกัน
- **bridge:**
  - เส้นทาง = (เชน, เหรียญ) ตั้งได้ทุกแบบ: token↔token, token↔native, native↔token
  - เพิ่มเชนใหม่ได้ไม่จำกัด (เชน EVM ใดก็ได้): ดีพลอย BwscBridgeEvm บนเชนนั้น, `setRoute` ทั้งสองฝั่ง, เพิ่มใน `chains` ของ `settings/config.js` (ขั้นตอนเต็มใน `deploy-kit/README.md`)
  - หน้า Bridge, กระเป๋า และ bridge-signer อ่านจาก `chains` เอง ไม่ต้องแก้โค้ด
  - เชนจำลองในเครื่องมี 2 เชน (BSC + "Ethereum (local)") จึงเทสหลายเชนทุกครั้ง
- **เหรียญใน `tokens`:** ใช้แค่กำหนดลำดับและชื่อเต็ม เหรียญที่ไม่อยู่ในรายการก็ใช้ได้ เว็บอ่านข้อมูลจากเชนเอง
- **ราคา:** ไม่มีราคาที่พิมพ์เองในค่าตั้งแล้ว ทุกราคา (เช่น APR ในหน้า Stake) อ่านจาก pool ของ BwscDex ตอนนั้น คิดเป็น USDT (`prices.unit`) ตาม mid-price ของเส้นทางที่ดีที่สุด เหรียญที่ไม่มีเส้นทางไป USDT จะขึ้น "—" ไม่เดา

## ระบบหลัก

**Swap (BwscDex v2)** · pool แบบ x·y=k (เหมือน Uniswap v2) ทำมาเพื่อดีพลอยครั้งเดียวแล้วใช้ได้นาน
- ทุกคู่อยู่ในโปรแกรมเดียว
- ทุกการเคลื่อนเงินมี **deadline** (เลยเวลา = ไม่รับ), ขั้นต่ำ/ขั้นสูง (slippage) และผู้รับ (`to`)
- สวาปได้ 2 แบบ: จ่ายเท่านี้ (`swap`) หรือได้เท่านี้ (`swapExactOut`)
- ส่วนแบ่ง LP โอนได้ / approve ให้โปรแกรมอื่นได้ (`transferShares`, `approveShares`, `transferSharesFrom`)
- ทุกคู่เก็บราคาเฉลี่ยตามเวลา (TWAP) ไว้ให้โปรแกรมอื่นใช้
- owner ดึง token ที่คนโอนเข้ามาผิดออกได้ (`skim`) เฉพาะส่วนที่เกิน reserve ของทุกคู่
- คู่ token↔token และ token↔BWSC: pool เก็บ BWSC เป็น wBWSC แต่ผู้ใช้ส่งและรับ BWSC ได้ตรง ๆ
- ค่าธรรมเนียมรายคู่ (default 0.30%, สูงสุด 1%) เข้า pool ให้คนวางสภาพคล่อง
- approve ครั้งเดียวต่อเหรียญ ใช้ได้ทุกคู่
- หยุดชั่วคราวแล้วยังถอนสภาพคล่องได้เสมอ
- owner ไม่มีทางแตะเงินใน pool

**Bridge (BWSC เป็นศูนย์กลาง ↔ เชน EVM)** · ล็อกและปล่อยทั้งสองฝั่ง ใช้ยอดสะสม
- ฝากที่ต้นทาง → bridge-signer เซ็นยอดสะสม (EIP-712) → relayer ส่ง claim ให้เอง → ปลายทางจ่าย "ยอดที่เซ็น − ที่เคลมแล้ว"
- ผู้ใช้ไม่ต้องกดเคลม และไม่ต้องมีค่า gas ฝั่งปลายทาง (กระเป๋าใหม่ได้ gas drop) ถ้า relayer ล่ม ผู้ใช้กด "Claim now" เองได้
- ใครส่ง claim ก็ได้ แต่เงินเข้ากระเป๋าเจ้าของเสมอ ลายเซ็นเก่าใช้จ่ายซ้ำไม่ได้
- ค่าธรรมเนียมเป็น % ต่อเส้นทาง หักตอนฝาก

**Staking (BwscStaking)** · 2 เฟส
1. owner สร้าง pool: เลือกเหรียญที่ฝากและเหรียญรางวัล (BWSC native หรือ token ก็ได้ทั้งคู่)
2. owner เติมรางวัลได้ทุกเมื่อ จำนวนและระยะเวลาเท่าไหร่ก็ได้

- **owner ถอนรางวัลออกไม่ได้**
- แบ่งรางวัลทุกวินาทีตามสัดส่วนที่ฝาก
- ถอนเงินฝากและเคลมรางวัลได้เสมอ

**Limit orders (BwscLimit)** · เหรียญแลกเหรียญในราคาที่ผู้ตั้งกำหนด
- ผู้ตั้งฝากเหรียญไว้ในโปรแกรม (เช่น 100 BWSC ขอ 230 USDT) เลือกได้ว่าขายแบ่งได้ไหม และหมดอายุเมื่อไหร่ (1 / 7 / 30 วัน / ไม่หมด)
- ผู้ซื้อจ่ายตามเรทเข้ากระเป๋าผู้ตั้งโดยตรง และได้เหรียญทันทีในธุรกรรมเดียว (หักค่าธรรมเนียมของเหรียญนั้น)
- **owner เพิ่มเหรียญที่อนุญาตเอง** และตั้งค่าธรรมเนียมแยกรายเหรียญ (สูงสุด 5%) ปิดเหรียญชั่วคราวได้
- ผู้ตั้งยกเลิกเอาเหรียญคืนได้เสมอ (แม้ pause / หมดอายุ / เหรียญถูกปิด) owner แตะเหรียญในออเดอร์ไม่ได้ ถอนได้แค่ค่าธรรมเนียม
- รองรับเหรียญและออเดอร์จำนวนมาก: ทุกรายการอ่านทีละหน้า, เรทดีสุดของแต่ละตลาดเก็บไว้บนเชน, เปิดได้ตลาดละ 500 ออเดอร์

**Multi transfer (BwscMultiSend)** · ส่งเหรียญเดียวให้หลายกระเป๋าในธุรกรรมเดียว
- BWSC native: แนบยอดรวมเป็น value โปรแกรมโอนต่อให้ทุกกระเป๋าในธุรกรรมเดียวกัน ไม่เหลือค้างในโปรแกรม
- token: อนุมัติยอดรวมก่อน แล้วโอนจากกระเป๋าผู้ส่งไปแต่ละกระเป๋าตรง ๆ (`transferFrom`) โปรแกรมไม่ถือเหรียญเลย
- ได้ทั้งหมดหรือไม่ได้เลย: ถ้าบรรทัดไหนโอนไม่ได้ ธุรกรรมนั้นยกเลิกทั้งก้อน
- สูงสุด 200 กระเป๋าต่อธุรกรรม (gas ราว 0.26M สำหรับ BWSC และ 0.9M สำหรับ token จาก 5M ต่อ block)
- **ไม่มี owner ไม่มีค่าธรรมเนียม ไม่มีอะไรให้ตั้ง** ดีพลอยแบบไม่มี upgrader โค้ดจึงเปลี่ยนไม่ได้ตลอดไป

ฟังก์ชันทั้งหมดของแต่ละโปรแกรมอธิบายไว้ที่หัวไฟล์ใน `deploy-kit/bwsc/` และ `deploy-kit/bsc/`

## Vercel

- build command `npm run build`, output `dist`
- `settings/config.js` commit ขึ้น git ได้ (ไม่มีความลับ) จึงไม่ต้องตั้ง Environment Variables
- **ห้ามใส่ private key ในเว็บ** key เดียวของระบบอยู่ที่ `bridge-signer/.env` บนเซิร์ฟเวอร์ของคุณ
