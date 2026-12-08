# মোবাইল থেকে Debug APK তৈরি

এই প্রজেক্টে GitHub Actions workflow যোগ করা হয়েছে: `.github/workflows/android-debug-apk.yml`। এটি GitHub-এ push করলে অথবা Actions থেকে Run workflow করলে Debug APK বানাবে।

## ধাপ
1. এই ZIP Extract করুন।
2. GitHub-এ নতুন একটি Private repository তৈরি করুন।
3. Extract করা প্রজেক্টের সব ফাইল ও ফোল্ডার repository-তে upload করুন। `.github` ফোল্ডারসহ সব ফাইল upload করতে হবে।
4. Upload শেষে GitHub repository-র **Actions** tab খুলুন।
5. **Build Android Debug APK** workflow নির্বাচন করুন।
6. **Run workflow** চাপুন। প্রথমবার workflow চালু করতে GitHub-এর Actions অনুমতি চাইলে enable করুন।
7. Build সফল হলে workflow run-এর নিচে **Artifacts** অংশ থেকে `asis-omor-enterprise-debug-apk` ডাউনলোড করুন।
8. Artifact ZIP খুলে `app-debug.apk` ফোনে নিন এবং ইনস্টল করুন। Android-এ প্রয়োজন হলে Settings থেকে ওই অ্যাপ/ব্রাউজারের জন্য **Install unknown apps** অনুমতি দিন।

## গুরুত্বপূর্ণ
- এই workflow শুধুমাত্র Debug APK তৈরি করে; Play Store release signing করে না।
- `app/google-services.json`-এ Firebase project configuration আছে। আপনার Firebase project-এ Android app-এর package name `com.aistudio.asisomor.kxmpzq`-এর সাথে মিল থাকতে হবে এবং Firebase Authentication/Firestore/অন্যান্য ব্যবহৃত পরিষেবা configure করতে হবে।
- Firebase App Check/Google sign-in বা cloud features প্রথমবার ব্যবহার করতে Firebase Console-এ প্রয়োজনীয় setup লাগতে পারে।
- ZIP-এ থাকা Firebase configuration public client configuration; GitHub repository Private রাখাই ভালো। কোনো service account key, keystore password বা private credential repository-তে দেবেন না।
- Build ব্যর্থ হলে GitHub Actions-এর failed run-এর শেষের error log সংরক্ষণ করে পাঠান।
