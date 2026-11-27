UBD 1960 Android app (WebView) - https://universalselfscorer.in/
1. Android Studio (Ladybug ya naya) install karein, is folder ko Open karein.
2. Gradle Sync hone dein (wrapper apne aap ban jayega).
3. Phone/emulator par Run karein, ya Build > Build APK(s).
4. Play Store ke liye: Build > Generate Signed App Bundle (.aab).
Website ka URL badalna ho to MainActivity.kt me `home` badlein.

Bina Android Studio ke APK (GitHub se):
1. github.com par free account banayein, naya repository banayein.
2. Is folder ki saari files (.github folder samet) repository me upload karein.
3. Actions tab > "Build APK" chalne dein (3-5 min). Run khol kar neeche Artifacts se UBD1960-apk download karein.
4. Zip extract karke app-debug.apk phone me install karein.

Play Store ke liye signed release (ek baar ka setup):
1. Apne computer par key banayein (password yaad rakhein):
   keytool -genkeypair -v -keystore ubd-release.jks -alias ubd -keyalg RSA -keysize 2048 -validity 10000
2. Key ko text me badlein: Windows: certutil -encode ubd-release.jks key.txt   |  Mac/Linux: base64 -w0 ubd-release.jks
3. GitHub repository > Settings > Secrets and variables > Actions me 4 secrets banayein:
   KEYSTORE_BASE64 (upar wala text), KEYSTORE_PASSWORD, KEY_ALIAS (ubd), KEY_PASSWORD
4. Actions me "Build APK" dobara chalayein. Artifacts me UBD1960-release milega:
   app-release.apk (install ke liye) aur app-release.aab (Play Store par upload ke liye).
5. ubd-release.jks ki backup surakshit rakhein. Ye kho gayi to app ko update nahi kar paayenge. Ise kisi ko na dein.
