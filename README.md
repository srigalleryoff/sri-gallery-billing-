# Sri Gallery Billing Android App

This Android Studio project packages the existing Sri Gallery billing page in an offline WebView. The supplied Sri Gallery Digital Products logo is used as the app launcher icon.

## Build APK
1. Upload this project folder to a GitHub repository (keep the `.github` folder).
2. Open the repository's **Actions** tab.
3. Select **Build Sri Gallery APK** and click **Run workflow** (or push to `main`).
4. When the run completes, open it and download the **Sri-Gallery-Billing-APK** artifact.
5. Extract the downloaded artifact ZIP; install `app-debug.apk` on Android.

## Notes
- Bills and settings are stored locally on this phone in the app's WebView storage.
- No account or internet connection is needed for creating and saving bills.
- PDF output uses Android's built-in Print service; choose **Save as PDF** in the print screen.
- WhatsApp sharing requires internet and WhatsApp.
- Backup export writes a JSON backup in the app's Documents folder; restore uses Android's file picker.
- This is a debug APK for personal use, not a Play Store release build.
