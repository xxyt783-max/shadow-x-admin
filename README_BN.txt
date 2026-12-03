SHADOW X — ROOT ONLY Admin Panel (Firebase Hosting Starter)

এই প্যাকেজে আগের Starter-এর ওয়েব ফাইল + Firebase Hosting deploy config আছে।

প্রথমে:
1) ZIP extract করুন।
2) firebase-config.js.example ফাইলের একটি কপি বানিয়ে নাম দিন firebase-config.js।
3) Firebase Console > Project settings > General > Your apps > SHADOW X ADMIN থেকে Web App config কপি করে firebase-config.js-এ বসান।
4) Firebase Authentication-এ Email/Password enabled রাখুন।
5) Firestore > Rules-এ এই প্যাকেজের firestore.rules প্রকাশ করুন।

Hosting প্রকাশ:
কম্পিউটারে Node.js ও Firebase CLI লাগবে।
Terminal/Command Prompt-এ এই ফোল্ডারে গিয়ে চালান:
  npm install -g firebase-tools
  firebase login
  firebase deploy --only hosting

প্রকল্প ID এই প্যাকেজে shadow-x-f29d0 হিসেবে সেট করা আছে।

ADMIN ACCESS — খুব গুরুত্বপূর্ণ:
Authentication > Users-এ user তৈরি করলেই সে Admin হয় না।
Dashboard কেবল Firebase custom claim admin=true থাকা account-কে প্রবেশ করতে দেয়।
এই claim অবশ্যই trusted Firebase Admin SDK দিয়ে, ব্যক্তিগত কম্পিউটারে project owner-কে সেট করতে হবে। Browser code বা public website থেকে admin claim সেট করবেন না।
Service-account JSON, private key, password বা secret কখনো ZIP-এ রাখবেন না বা কাউকে পাঠাবেন না।

LICENSE:
এই UI random license key তৈরি করে এবং Firestore-এ key-এর SHA-256 hash রাখে।
Android app-এর জন্য নিরাপদ license validation করতে আলাদা trusted backend endpoint প্রয়োজন। শুধু APK-এর ভিতরে key check রাখলে সেটি নিরাপদ নয়।
এটি একটি starter; সম্পূর্ণ production-ready backend নয়।
শুধু নিজের/অনুমোদিত অ্যাপ পরিচালনায় ব্যবহার করুন।
