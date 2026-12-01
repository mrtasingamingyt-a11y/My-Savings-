MY SAVINGS v3.1 — GOOGLE DRIVE BACKUP + RESTORE

ZIP-এর index.html, app.js, service-worker.js ফাইলগুলো তোমার GitHub repository-র একই নামের পুরোনো ফাইলের জায়গায় Upload করে Commit changes করো। manifest.webmanifest এবং icons ফোল্ডার আগের মতোই রাখবে।

Google Drive চালু করার ধাপ:
1) Google Cloud Console: https://console.cloud.google.com/ এ গিয়ে একটি Project তৈরি করো।
2) APIs & Services > Library থেকে Google Drive API Enable করো।
3) Google Auth Platform / OAuth consent screen সেটআপ করো। External হলে নিজের Gmail-কে Test user হিসেবে যোগ করো (Testing অবস্থায়)।
4) Credentials > Create Credentials > OAuth client ID > Web application নির্বাচন করো।
5) Authorized JavaScript origins-এ ঠিক এই Origin যোগ করো:
   https://mrtasingamingyt-a11y.github.io
6) OAuth Client ID কপি করো। Client Secret লাগবে না এবং ওয়েবসাইটে কখনো Client Secret বসাবে না।
7) ওয়েবসাইট খুলে Google Drive Backup অংশে Client ID বসিয়ে Save করো। তারপর Connect Google Drive চাপো এবং Google permission Allow করো।
8) প্রথমবার Connect সফল হলে প্রথম Backup নিজে থেকেই তৈরি হবে। এরপর ওয়েবসাইট খোলা থাকা অবস্থায় সেভ/এডিট/ডিলিট করলে কয়েক সেকেন্ড পর Auto Backup হবে। Backup Now দিয়েও হাতে করতে পারবে।
9) Restore Latest Backup চাপলে Drive-এর সর্বশেষ backup দিয়ে এই ব্রাউজারের হিসাব Replace হবে। Restore-এর আগে বর্তমান JSON backup নামিয়ে রাখা ভালো।

গুরুত্বপূর্ণ:
- Google Drive ব্যাকআপ appDataFolder-এ রাখা হয়; এটি Drive-এর সাধারণ My Drive ফোল্ডারে দেখা যায় না।
- সাইট বন্ধ থাকলে বা Google access token মেয়াদ শেষ হলে Auto Backup চলবে না। আবার সাইট খুলে Connect করতে হতে পারে।
- এটি background server backup নয়; ব্রাউজার/ওয়েবসাইট খোলা থাকা দরকার।
- Client ID public identifier; Client Secret কখনো client-side website code-এ দেবে না।
- আগের localStorage key অপরিবর্তিত রাখা হয়েছে: mySavings.v3.data এবং mySavings.v3.otherGoal। একই browser profile-এ deploy করলে বর্তমান local হিসাব থাকার কথা। তবুও আগে Download Backup (JSON) করে রাখো।
