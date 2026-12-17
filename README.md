# Family Planning Inspector (প্রাথমিক সংস্করণ ০.১)

## অন্তর্ভুক্ত
- বাংলা Android WebView অ্যাপ
- রিপোর্ট রিটার্নের তালিকা ও প্রাথমিক ইনপুট
- মাসিক কর্মসূচি যোগ/দেখা/মোছা
- পরিবার পরিকল্পনা পদ্ধতির স্বাভাবিক ও প্রসব-পরবর্তী হিসাব
- ডিভাইসের LocalStorage-এ প্রাথমিক অফলাইন সংরক্ষণ
- CSV এক্সপোর্ট এবং প্রিন্ট/PDF ডায়ালগ
- GitHub Actions দিয়ে Debug APK build

## গুরুত্বপূর্ণ সীমাবদ্ধতা
এটি প্রথম UI/লোকাল প্রোটোটাইপ। প্রকৃত বহু-ব্যবহারকারী লগইন, অ্যাডমিন অনুমতি, Firebase/অনলাইন সিঙ্ক, নিরাপদ ক্লাউড ব্যাকআপ, ডেটা-লেভেল অ্যাক্সেস কন্ট্রোল এখনো সক্রিয় নয়। Firebase project তৈরি ও configuration যোগ করে Authentication, Firestore security rules এবং offline sync পরের ধাপে যুক্ত করতে হবে। ডেমো role selector প্রকৃত নিরাপত্তা নয়।

## APK তৈরি
1. ZIP Extract করে সব ফাইল GitHub repository-র root-এ আপলোড করুন।
2. GitHub-এর Actions ট্যাবে যান।
3. `Build Android APK` workflow চালান।
4. সফল হলে Artifacts থেকে `FamilyPlanningInspector-debug` ডাউনলোড করুন।

Package: `bd.gov.fpi`
