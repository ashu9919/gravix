# AAB banane ke steps
1. Node.js (22 ya naya) aur Android Studio install karo.
2. `capacitor.config.json` mein `yourname` badlo. Publish ke baad ye ID nahi badal sakti.
3. Is folder mein chalao:
       npm install
       npx cap add android
       npx cap sync
       npx cap open android
4. Vibration ke liye `android/app/src/main/AndroidManifest.xml` mein `<application` se pehle likho:
       <uses-permission android:name="android.permission.VIBRATE" />
5. App icon: `app/res` par right-click > New > Image Asset > `store/icon-512.png` chuno.
6. Phone pe Run karke test karo.
7. Build > Generate Signed App Bundle. Keystore aur password ka backup rakho.
8. `app-release.aab` ko Play Console mein upload karo.
