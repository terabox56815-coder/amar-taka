# আমার টাকা — Phone-first Money Manager (V2.1)

এটি Android ফোন থেকেই ব্যবহার, ইনস্টল, ব্যাকআপ এবং GitHub Pages-এ প্রকাশ করার জন্য তৈরি।

## ফাইল
- `index.html` — অ্যাপ
- `manifest.webmanifest` — Home Screen install সেটিং
- `sw.js` — অ্যাপ শেল অফলাইন ক্যাশ
- `icon.svg` — অ্যাপ আইকন

## Android ফোনে GitHub Pages প্রকাশ
1. ZIP ফাইলটি ফোনে ডাউনলোড করে Files অ্যাপ থেকে Extract করো।
2. Chrome-এ https://github.com খুলে লগইন করো।
3. `+` → New repository চাপো। Repository name `amar-taka` দাও; Public নির্বাচন করে Create repository করো।
4. Repository-তে Add file → Upload files চাপো।
5. Extract করা `amar-taka-phone` ফোল্ডারের ভেতরের চারটি ফাইল একসঙ্গে নির্বাচন করে আপলোড করো: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`। README চাইলে সেটিও দাও।
6. নিচে Commit changes চাপো।
7. Repository-র Settings → Pages → Build and deployment-এ Deploy from a branch নির্বাচন করো।
8. Branch `main`, folder `/(root)` বেছে Save করো।
9. Pages-এর দেওয়া `https://তোমার-ইউজারনেম.github.io/amar-taka/` লিংক খোলো।
10. Chrome-এর ⋮ মেনু → Add to Home screen / Install app চাপো।

## ফোনে আপডেট
পরেরবার কোড পরিবর্তন করলে GitHub repository-তে একই ফাইল নতুন করে আপলোড করে Commit changes করো। অ্যাপ পুরোপুরি বন্ধ করে আবার খুললে নতুন সংস্করণ লোড হবে। প্রয়োজনে Chrome-এর সাইট ডেটা/ক্যাশ রিফ্রেশ করো, তবে Local Storage মুছবে না—তাহলে হিসাব হারাতে পারো।

## ডেটা কোথায় থাকে
- Local Storage: এই ফোনের এই ব্রাউজারে থাকে; অফলাইনেও হিসাব এন্ট্রি করা যায়।
- JSON Backup: Settings থেকে নিয়মিত ডাউনলোড করে Google Drive বা ফোনের নিরাপদ ফোল্ডারে রাখো।
- Cloud Sync: Google/Firebase ক্লাউড সিঙ্কের জন্য Firebase project config ও নিরাপত্তা rules সেটআপ করতে হবে। এটি আলাদা এককালীন সেটআপ; শুধু GitHub Pages প্রকাশ করলেই cloud sync সক্রিয় হয় না।

## Firebase ক্লাউড সিঙ্ক
`index.html`-এর `firebaseConfig`-এ Firebase Console থেকে নিজের Web App config বসাও। Google Authentication enable, GitHub Pages domain Authorized domains-এ যোগ, Firestore চালু এবং README-তে আগের Firebase setup guide-এর মতো UID-ভিত্তিক নিরাপত্তা Rules প্রকাশ করতে হবে। Rules কখনো public read/write কোরো না।

## গুরুত্বপূর্ণ
- GitHub Pages-এ প্রকাশ করতে কম্পিউটার লাগে না; ফোনের Chrome যথেষ্ট।
- অ্যাপের অফলাইন ক্যাশে অ্যাপ খোলা যাবে; প্রথমবার সাইট লোড/ইনস্টল করতে ইন্টারনেট দরকার।
- Firebase cloud sync একাধিক ডিভাইসে ডেটা সিঙ্কের জন্য। একই সময়ে একাধিক ডিভাইসে অফলাইন পরিবর্তন করলে conflict হতে পারে; আগে JSON backup রাখবে।
