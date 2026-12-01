MY SAVINGS PWA INSTALL FIX

এই আপডেটে PWA install-এর প্রয়োজনীয় manifest ও icon যোগ করা হয়েছে এবং service worker install fail না করার মতো করে ঠিক করা হয়েছে।

GitHub update:
1. ZIP Extract করো।
2. manifest.webmanifest ফাইলটি repository root-এ upload করো।
3. service-worker.js পুরোনো ফাইলের জায়গায় replace করো।
4. icons ফোল্ডারসহ icon-192.png ও icon-512.png upload করো।
5. index.html-এ এই লাইনগুলো আছে কি না নিশ্চিত করো:
   <link rel="manifest" href="./manifest.webmanifest">
   <meta name="theme-color" content="#0b1220">
   এবং service worker registration:
   navigator.serviceWorker.register('./service-worker.js')
6. Commit changes করো এবং Pages deploy শেষ হওয়া পর্যন্ত অপেক্ষা করো.

ফোনে:
1. Chrome-এ https://mrtasingamingyt-a11y.github.io/My-Savings/ খোলো।
2. Site settings > Storage > Clear data না করাই ভালো, এতে local savings মুছে যেতে পারে।
3. Chrome menu > Settings > Site settings > All sites থেকে My Savings-এর পুরোনো site data/cache মুছলে localStorage-ও মুছে যেতে পারে—তাই আগে Google Drive Backup নিশ্চিত করো।
4. Chrome বন্ধ করে আবার খোলো; site reload করো।
5. Chrome menu (⋮) > Install app অথবা Add to Home screen চেষ্টা করো।

সতর্কতা: browser-এর site data clear করলে local savings data হারাতে পারে। আগে Google Drive backup/JSON export নিশ্চিত করো।
