# کلاس آنلاین - مدرسه مجازی برای کودکان

## نمای کلی (Overview)
پلتفرم کلاس آنلاین به زبان فارسی برای دخترهای زیر 10 سال. این پروژه یک سیستم آموزش آنلاین کامل با قابلیت‌های ویدیو/صوتی، پنل معلم و دانش‌آموز، و انیمیشن‌های سه‌بعدی ارائه می‌دهد.

## ویژگی‌های اصلی (Core Features)
- ✅ رابط کاربری فارسی با راست‌چین (RTL)
- ✅ ویدیو/صوتی کلاس با WebRTC و Socket.io
- ✅ پنل معلم با ایجاد کلاس و مدیریت دانش‌آموزان
- ✅ پنل دانش‌آموز با ورود به کلاس
- ✅ انیمیشن‌های CSS با اشکال شناور و گرادیانت رنگی
- ✅ طراحی دوستانه برای کودکان با رنگ‌های صورتی، بنفش و آبی پاستلی
- ✅ چت آنلاین با پشتیبانی فارسی
- ✅ قابلیت دست بالا بردن برای دانش‌آموزان
- ✅ کنترل‌های میکروفون و ویدیو
- ✅ مدیریت دانش‌آموزان توسط معلم (خاموش/روشن کردن میکروفون)

## معماری پروژه (Architecture)

### Frontend (GatsbyJS + React)
- **Pages:**
  - `/` - صفحه اصلی با انتخاب نقش (معلم/دانش‌آموز)
  - `/teacher` - پنل معلم برای ایجاد کلاس
  - `/student` - پنل دانش‌آموز برای ورود به کلاس
  - `/classroom` - اتاق کلاس با ویدیو/صوتی و چت

- **Components:**
  - `ThreeBackground` - انیمیشن‌های CSS پس‌زمینه با اشکال شناور

- **Styling:**
  - Tailwind CSS با تنظیمات سفارشی فارسی
  - فونت Vazir برای متن فارسی
  - طراحی دوستانه کودک با دکمه‌های بزرگ و رنگ‌های شاد

### Backend (Node.js + Express + Socket.io)
- سرور WebRTC Signaling
- مدیریت اتاق‌ها و کاربران
- رویدادهای real-time:
  - join-room, user-connected, user-disconnected
  - send-signal, return-signal (WebRTC)
  - chat-message, raise-hand
  - mute-student, unmute-student

### فناوری‌های استفاده شده
- **Frontend:** GatsbyJS, React
- **Real-time:** Socket.io (client & server)
- **WebRTC:** simple-peer
- **Styling:** Tailwind CSS, PostCSS, CSS Animations
- **Backend:** Node.js, Express

## راه‌اندازی و اجرا (Setup)

### Development
```bash
# نصب وابستگی‌ها
npm install

# اجرای سرور و فرانت‌اند
npm run develop  # Gatsby frontend on port 5000
npm run server   # Socket.io server on port 3001
```

### Workflows
- **Frontend:** `gatsby develop -H 0.0.0.0 -p 5000`
- **Server:** `node server/index.js`

## تغییرات اخیر (Recent Changes)
**تاریخ: 13 اکتبر 2025**
- ✅ راه‌اندازی اولیه پروژه با GatsbyJS
- ✅ پیکربندی پشتیبانی زبان فارسی و RTL
- ✅ ایجاد سرور Socket.io با WebRTC signaling
- ✅ پیاده‌سازی انیمیشن‌های CSS (جایگزین Three.js برای سازگاری بهتر)
- ✅ ساخت پنل‌های معلم و دانش‌آموز
- ✅ پیاده‌سازی اتاق کلاس با ویدیو/صوتی
- ✅ افزودن چت و قابلیت دست بالا
- ✅ اضافه کردن مدیریت دانش‌آموزان برای معلم
- ✅ رفع مشکلات WebRTC signaling با استفاده از socket ref
- ✅ اضافه کردن قابلیت force-mute برای معلم

## بهبودهای آینده (Future Enhancements)
- [ ] اجرای کامل force-mute در لایه WebRTC (جلوگیری از جریان صوت در peer connections)
- [ ] نمایش وضعیت مute در لیست دانش‌آموزان معلم
- [ ] ضبط کلاس و ذخیره‌سازی
- [ ] اشتراک صفحه نمایش
- [ ] تخته سفید تعاملی
- [ ] سیستم تکالیف و نمره‌دهی
- [ ] پنل والدین برای نظارت
- [ ] Gamification با نشان‌ها و پاداش‌ها

## ملاحظات امنیتی (Security)
- استفاده از WebRTC برای ارتباط peer-to-peer
- Socket.io با CORS configuration
- نیاز به افزودن احراز هویت و مجوزدهی در آینده

## یادداشت‌های توسعه‌دهنده
- فایل‌های کلاسروم در `src/pages/classroom.js` هستند
- سرور Socket.io در `server/index.js` است
- انیمیشن‌های CSS در `src/components/ThreeBackground.js` هستند
- استایل‌های global در `src/styles/global.css` هستند
- Three.js جایگزین شد با CSS animations به دلیل مشکلات WebGL در محیط Replit
