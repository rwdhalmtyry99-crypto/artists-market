# خطوات رفع سوق الرسامين
1. أنشئي مشروع Firebase جديد (يفضل غير hinaacard عشان ما تتداخل القواعد).
2. فعّلي Authentication > Sign-in method > Google.
3. فعّلي Firestore Database، وبعدها الصقي محتوى firestore.rules في تبويب Rules.
4. من Project settings أضيفي Web app وانسخي firebaseConfig والصقيه في index.html.
5. استبدلي YOUR-DOMAIN في index.html و robots.txt و sitemap.xml بدومينك.
6. ارفعي بـ Firebase CLI: firebase deploy (يحتاج كمبيوتر).
7. أضيفي دومينك في Hosting > Add custom domain، ثم سجلي الموقع في Google Search Console.
