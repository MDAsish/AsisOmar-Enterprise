# Asis Omor Enterprise — দীর্ঘমেয়াদি রক্ষণাবেক্ষণ পরিকল্পনা

## গুরুত্বপূর্ণ সীমাবদ্ধতা
২০–৪০ বছর নিরবচ্ছিন্নভাবে চলার নিশ্চয়তা কোনো অ্যাপ, Android সংস্করণ, ফোন, Firebase বা ক্লাউড পরিষেবা দিতে পারে না। লক্ষ্য হলো ডেটা বহনযোগ্য রাখা, নিয়মিত ব্যাকআপ, যাচাইকৃত রিস্টোর, নিরাপত্তা আপডেট এবং ধাপে ধাপে প্রযুক্তি হালনাগাদ করা।

## এই প্রজেক্টে বর্তমানে যা আছে (কোড পর্যালোচনা অনুযায়ী)
- Kotlin + Jetpack Compose Android অ্যাপ।
- Firebase Authentication / Cloud Firestore-ভিত্তিক অনলাইন ডেটা।
- Room স্থানীয় ডেটাবেসে ক্যাশ ও pending sync operation রাখে; এটি বর্তমানে পূর্ণ ব্যবসায়িক ডেটাবেসের একমাত্র কপি নয়।
- JSON আর্কাইভ Schema Version 2-এ shops, products, customers, suppliers, sales, purchases, expenses, cashbook ও staff রপ্তানি করে।
- Restore বর্তমান লগইন করা Firebase ব্যবহারকারীর অধীনে ডেটা যোগ/আপডেট করে।
- Audit log, AI call records, local pending sync queue, app preferences এবং সব device-local ফাইল বর্তমান JSON archive-এ অন্তর্ভুক্ত নয়।
- Room database বর্তমানে version 1 এবং schema export বন্ধ; ভবিষ্যৎ Room schema পরিবর্তনে migration লিখতে হবে।

## বাধ্যতামূলক ব্যাকআপ নীতি
1. প্রতিদিন কাজ শেষে JSON archive export করুন।
2. অন্তত ৩টি কপি রাখুন: ফোনের বাইরে একটি কম্পিউটার/USB, একটি আলাদা cloud drive, এবং একটি অফলাইন/অন্য স্থানের কপি।
3. মাসে অন্তত একবার আলাদা টেস্ট অ্যাকাউন্ট/টেস্ট ডিভাইসে restore পরীক্ষা করুন।
4. ব্যাকআপ ফাইলের নামের সঙ্গে তারিখ দিন; যেমন `asis-archive-YYYY-MM-DD.json`।
5. সংবেদনশীল গ্রাহক/ব্যবসার তথ্যের ফাইল এনক্রিপ্ট করে রাখুন এবং পাসওয়ার্ড আলাদা নিরাপদ স্থানে রাখুন।
6. শুধু অ্যাপের “সর্বশেষ ব্যাকআপ” তারিখকে ব্যাকআপের প্রমাণ মনে করবেন না; ফাইলটি অন্য স্থানে আছে এবং খুলে পড়া যায় তা যাচাই করুন।

## রিলিজ ও আপডেট নীতি
- প্রতিটি প্রকাশের আগে `versionCode` বাড়ান; `versionName`-এ অর্থবহ সংস্করণ দিন।
- একই Android applicationId এবং একই release signing key বহু বছর নিরাপদে সংরক্ষণ করুন। Key হারালে পুরোনো ইনস্টলেশনে স্বাভাবিক update দেওয়া কঠিন/অসম্ভব হতে পারে।
- signing key ও Firebase service credentials GitHub-এ commit করবেন না; GitHub Actions Secrets ব্যবহার করুন।
- প্রতিটি রিলিজে unit tests, Firestore rules tests, debug/release build এবং বাস্তব ফোনে smoke test চালান।
- Gradle, Android Gradle Plugin, Kotlin, Firebase SDK ও Android target SDK নিয়মিত আপডেট করুন; সবকিছু একসঙ্গে না বদলে ছোট ধাপে আপডেট ও পরীক্ষা করুন।
- Git repository-তে release tag ও source archive রাখুন।

## ডেটাবেস পরিবর্তনের নিয়ম
- বিদ্যমান Firestore field বা collection হঠাৎ rename/delete করবেন না। আগে backward-compatible নতুন field যোগ করুন, পুরোনো ও নতুন অ্যাপ সংস্করণে পরীক্ষা করুন, তারপর আলাদা migration পরিকল্পনা করুন।
- Room-এর `version` বাড়ালে বাধ্যতামূলকভাবে `Migration(old, new)` লিখুন এবং migration test করুন। `fallbackToDestructiveMigration()` ব্যবহার করবেন না।
- JSON archive-এর `schemaVersion` পরিবর্তন করলে পুরোনো schema থেকে নতুন schema-তে পরীক্ষিত converter রাখতে হবে। পুরোনো archive import করার পরীক্ষা ছাড়া schema বদলাবেন না।
- আর্থিক লেনদেনের পুরোনো রেকর্ড overwrite/delete না করে correction বা reversal entry রাখার নীতি অনুসরণ করুন।

## বার্ষিক রক্ষণাবেক্ষণ তালিকা
- [ ] নতুন Android OS ও অন্তত একটি পুরোনো সমর্থিত ফোনে পরীক্ষা
- [ ] পূর্ণ ব্যাকআপ export এবং restore পরীক্ষা
- [ ] Firebase billing, quotas, security rules ও account access যাচাই
- [ ] dependencies ও security advisories পর্যালোচনা
- [ ] signing key, repository access ও recovery contact যাচাই
- [ ] ব্যবসার ডেটা CSV/PDF/JSON-এর মতো উন্মুক্ত ফরম্যাটে পড়া যায় কি না যাচাই

## গুরুত্বপূর্ণ অপারেশনাল সতর্কতা
Cloud Firestore-এর ডেটা সংরক্ষণ, মূল্য, অঞ্চল, সীমা ও নীতিমালা Google-এর পরিষেবা ও অ্যাকাউন্টের ওপর নির্ভরশীল। Firebase প্রকল্পের মালিকানা, billing ও account recovery নিয়ন্ত্রণ ব্যবসার মালিকের হাতে থাকতে হবে। কোনো একক ক্লাউড সরবরাহকারীকে একমাত্র ব্যাকআপ হিসেবে ব্যবহার করবেন না।

এই ডকুমেন্ট একটি রক্ষণাবেক্ষণ পরিকল্পনা; এটি ২০–৪০ বছরের uptime, data retention, cloud availability বা ভবিষ্যৎ Android compatibility-এর গ্যারান্টি নয়।
