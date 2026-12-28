AQSA Paramedic Manager — Android Studio Project

এই ZIP-এ আপনার দেওয়া HTML অ্যাপটি Android WebView অ্যাপ হিসেবে যুক্ত করা হয়েছে।

APK বানানোর ধাপ:
1. কম্পিউটারে Android Studio ইনস্টল করুন।
2. Android Studio থেকে এই ZIP Extract করা ফোল্ডারটি Open করুন।
3. Gradle Sync সম্পন্ন হতে দিন (ইন্টারনেট লাগবে)।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
5. APK তৈরি হলে Android Studio-র notification থেকে Locate চাপুন।

গুরুত্বপূর্ণ:
- অ্যাপটি প্রথমবার চালু হলে Tailwind CSS, Chart.js, Lucide icons ও Google Fonts লোড করতে ইন্টারনেট প্রয়োজন হবে।
- HTML-এর রোগী/হিসাবের তথ্য localStorage-এ থাকে; WebView-এর অ্যাপ ডেটা মুছলে তথ্য হারাতে পারে। নিয়মিত Export JSON Backup ব্যবহার করুন।
- Android WebView-এ প্রিন্ট ও ফাইল ডাউনলোডের আচরণ ডিভাইসভেদে পরীক্ষা করুন।
- এটি একটি Android Studio source project; এই ZIP নিজে APK নয়।
