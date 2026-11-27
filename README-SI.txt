LP-POS Android App project
==========================

මෙය LP-POS සඳහා Android WebView App project එකකි.
App නම: LP-POS
Application ID: lk.lppos.app

වැදගත්:
මෙම පරිසරයේ Android SDK / Build Tools නොමැති නිසා සෘජුව APK binary එක compile කර නැත.
මෙම source project එකෙන් APK එකක් සාදාගත හැක.

Android Studio මඟින් APK සාදන ආකාරය:
1. Android Studio ස්ථාපනය කර විවෘත කරන්න.
2. File > Open තෝරා මේ project folder එක (LP-POS-Android) තෝරන්න.
3. Gradle sync අවසන් වනතුරු සිටින්න. Android SDK Platform 35 සහ Build Tools 35.0.0 install කිරීමට ඉල්ලුවොත් install කරන්න.
4. Build > Build Bundle(s) / APK(s) > Build APK(s) තෝරන්න.
5. Build අවසන් වූ විට app/build/outputs/apk/debug/app-debug.apk ගොනුව ලැබේ.
6. APK එක Android phone එකට යවා විවෘත කර Install කරන්න. Android විසින් ඉල්ලුවහොත් මේ ගොනුව සඳහා Install unknown apps අවසරය දෙන්න.

GitHub Actions මඟින් Cloud build:
1. මේ folder එක GitHub repository එකකට upload කරන්න.
2. GitHub repository එකේ Actions tab එක විවෘත කරන්න.
3. Build LP-POS APK workflow එක තෝරා Run workflow කරන්න.
4. Build අවසන් වූ පසු LP-POS-debug-apk artifact එක Download කරන්න.
5. ZIP එක Extract කර app-debug.apk Install කරන්න.

App ක්‍රියාකාරීත්වය:
- HTML POS app එක APK තුළ local asset එකක් ලෙස ඇතුළත් කර ඇත.
- Internet අවශ්‍ය වන්නේ Tailwind CSS, Google Fonts සහ Lucide icon library වැනි CDN සම්පත් ලබාගැනීමටයි.
- POS දත්ත WebView localStorage තුළ සුරැකේ. App data clear කිරීම හෝ uninstall කිරීමෙන් දත්ත මැකිය හැක. Backup භාවිතා කරන්න.
- Receipt print සඳහා Android print dialog bridge එකක් ඇතුළත් කර ඇත.
- මෙය debug APK project එකකි; Play Store release signing සකස් කර නැත.
