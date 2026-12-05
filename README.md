# User Context Menu Command (Right-click)

> A command that shows up when you right-click any member → Apps, and displays their account info: ID, account creation date and the date they joined the server.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/user-context-menu)

**Language:** JavaScript  
`Discord` `Discord.js` `Context Menu` `User Info` `Utility` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `user-info-menu.js` file inside the `commands` folder
2. In your command handler register `command.data.toJSON()` as usual, and in `interactionCreate` change the `isChatInputCommand()` check to `isChatInputCommand() || i.isContextMenuCommand()`
3. Start with {{Run command}} then right-click any member → Apps

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `user-info-menu.js` داخل مجلد `commands`
2. في هاندلر الأوامر سجّل `command.data.toJSON()` كالمعتاد، وفي `interactionCreate` استبدل شرط `isChatInputCommand()` بـ `isChatInputCommand() || i.isContextMenuCommand()`
3. شغّل {{أمر التشغيل}} ثم كليك يمين على أي عضو ← Apps

## 💻 Code

See [`user-info-menu.js`](user-info-menu.js).

## 📝 بالعربي

**كود أمر قائمة السياق (كليك يمين على عضو)**

أمر يظهر عند الضغط كليك يمين على أي عضو ← التطبيقات، ويعرض معلومات حسابه: المعرّف وتاريخ إنشاء الحساب وتاريخ دخوله السيرفر.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/user-context-menu/releases)
