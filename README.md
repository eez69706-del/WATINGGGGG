# WaitRoom 🎙

غرفة انتظار مباشر — المقدم يفتح جلسة والمشاركون ينبهونه بزر أحمر كبير.

## رفع على Railway (مجاني)

1. ارفع هذا الفولدر على GitHub repo جديد
2. روح [railway.app](https://railway.app) وسجل بحساب GitHub
3. اضغط **New Project** → **Deploy from GitHub repo** → اختر الـ repo
4. Railway يشتغل تلقائي ويعطيك رابط مثل `https://waitroom.up.railway.app`
5. شارك الرابط مع الجميع ✅

## هيكل المشروع

```
waitroom/
├── server.js          ← الباك اند (Node.js + WebSocket)
├── package.json
└── public/
    └── index.html     ← الفرونت اند
```

## تشغيل محلي

```bash
npm install
node server.js
# افتح http://localhost:3000
```
