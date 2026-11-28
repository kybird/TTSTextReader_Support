# TTSTextViewer Privacy Policy

TTSTextViewer (hereinafter "the App") takes user privacy seriously and complies with applicable laws. This policy clearly discloses what information is collected within the App and how it is used.

---

## 1. Information We Collect and How We Collect It

The App collects minimal information necessary to provide its services.

- **Advertising Identifier (AD_ID / IDFA)**: May be collected for displaying in-app banner ads and providing personalized advertising.
- **In-App Purchase Information**: When purchasing subscription products (ad removal), receipt information from Google Play / Apple App Store is referenced to verify payment status. (Financial information such as card numbers is not directly collected.)
- **Device Information**: Device model name, OS version, etc. may be collected for app troubleshooting and optimization.
- **Diagnostic Feedback**: Only when the user directly chooses 'Send Diagnostic Feedback', the app state and error information are transmitted to the developer's server together with the text of the sentence being read at that moment, for troubleshooting. Nothing is sent unless the user sends it.
- **Google Account Information**: When creating an account with Google Sign-In, the email address, name (display name), and profile photo URL are collected and kept through Firebase Authentication. The main features (opening and reading documents) are available without signing in.
- **Reading Progress Sync**: When signed in with Google, the file name, last reading position, and progress percentage of documents are stored per account in the developer's cloud database (Firestore) so that reading can continue across devices. The content of documents is not transmitted.
- **App Settings and Usage Records**: App settings, bookmarks, last reading position, premium subscription status, etc. are stored in the device's local storage for user convenience. (When signed in, only the file name and reading position are synced as described in 'Reading Progress Sync' above.)

## 2. Purpose of Personal Information Use

- **Ad Display**: Providing banner ads through Google AdMob
- **Subscription Service**: Verifying payment status and activating features for the 'Background Playback + Ad Removal' premium product
- **Service Improvement**: Error analysis and feature enhancement
- **Account and Sync**: Managing the Google Sign-In account and syncing reading positions across devices
- **Reading Web Pages**: Opening a web page at the address entered by the user to read its content aloud

## 3. Third-Party Services and Data Sharing

The App utilizes the following professional services for smooth service provision:

- **Google AdMob**: Ad display and tracking (in compliance with Google AdMob policies)
- **Google Play Billing / Apple In-App Purchase**: In-app purchase processing and management
- **Firebase**: App analytics and crash report collection (Analytics, Crashlytics), Google Sign-In account management (Authentication), and storage of synced reading progress (Firestore)
- **HuggingFace (huggingface.co)**: Downloading high-quality AI TTS voice synthesis models (only when the user chooses to download models)
- **Gutendex / Project Gutenberg**: Public domain book search, catalog browsing, cover display, and book downloads. Search terms entered by the user and selected language/subject filters are transmitted to Gutendex, and book files are downloaded from the respective download server to the device.
- **Wikisource (wikisource.org)**: Multilingual public literature search and full-text download from the Wikimedia Foundation. Search terms entered by the user and selected language edition (ko/en/zh/ja/es/fr) are transmitted to the corresponding language's Wikisource server (`{lang}.wikisource.org`), and the selected work's full text (HTML) is downloaded to the device, converted to plain text, and saved.
- **Aozora Bunko (www.aozora.gr.jp)**: Japanese classical literature archive. The work catalog (CSV, approximately 2MB) is downloaded upon first access and cached on the device; subsequent search and category filtering are performed offline on the device. The full text (Shift_JIS encoded zip) of works the user chooses to download is downloaded to the device, converted to UTF-8, and saved. All works are in the public domain.
- **Operating System TTS Provider**: When the user selects a system voice, the text to be read is transmitted to the operating system's TTS service (Android, iOS, etc.). Whether processing is on-device or online depends on the selected system voice, OS settings, and provider policies.
- **Websites Opened by the User**: The address entered in 'Open URL' is requested directly from that website, and the page content is extracted on the device. The addresses visited and the browsing history are not transmitted to the developer. If the website uses cookies or similar technologies, they are handled under that website's own policies.

## 4. Advertising and Subscription Policies

- **Banner Ads**: Google AdMob banner ads are displayed in some parts of the App.
- Ads are served according to Google AdMob default settings, and users can opt out of personalized advertising through OS settings.
- **Ad-Free Subscription**: When a user purchases a premium subscription, background playback is activated, all banner ads are removed, and benefits are maintained for the duration of the subscription.

## 5. Data Retention and Disposal

- The App does not directly store users' sensitive personal information on a server.
- Advertising identifiers and payment tokens are managed according to each operating system's (Android/iOS) and store's policies.
- When a user deletes the App or discontinues service, collected advertising identifier information is immediately invalidated.
- App settings, bookmarks, and other locally stored data are kept only on the device and deleted when the App is uninstalled.
- AI voice synthesis model files are downloaded to device storage and can be deleted by the user or by uninstalling the App.
- Book files downloaded from Project Gutenberg and library information are stored on the device and removed when the user deletes them from the App or uninstalls the App.
- Text files downloaded from Wikisource are similarly stored on the device and removed when the user deletes them or uninstalls the App.
- Aozora Bunko work catalog cache and downloaded work text files are also stored on the device and removed when the user deletes them or uninstalls the App.
- **Text Processing**: When using the App's local AI voices, document content is processed within the device. When using system voices, processing methods follow the operating system's TTS settings and provider policies.
- **Voice Cloning Audio Processing**: In the 'Create My Voice' feature, recorded or imported audio (microphone recording/WAV file) is analyzed on-device only, and only the analysis result (voice characteristics) is stored on the device. Original audio files are not transmitted to or stored on a server. Microphone permission is requested only when using the feature. Created voices can be deleted within the App or are removed when the App is uninstalled.
- Google account information and synced reading progress records are deleted together when the account is permanently deleted.
- The text of web pages extracted through 'Open URL' is stored on the device only, up to the 50 most recent pages (older ones are replaced automatically), and is removed when the App is uninstalled.
- **Retention Required by Law**: Purchase records that must be retained under applicable laws (the product purchased and the purchase date, without your account identifier) are kept separately from other data for 5 years after account deletion, and then destroyed.

## 6. User Rights and Opt-Out Methods

Users can refuse or withdraw consent to personal information collection at any time through OS settings:
- **Android**: Settings > Google > Ads > Opt out of Ads Personalization
- **iOS**: Settings > Privacy & Security > Tracking > Turn off Allow App to Track

## 7. Account and Data Deletion

Users can request deletion of their account and related data at any time.

- **In-app deletion**: Settings > Account Management > Delete Account
- **Email request**: Request account deletion via kybirdlabs@gmail.com
- **Deletion guide page**: https://kybird.github.io/TTSTextReader_Support/account-deletion.html (available without the App)

When you request deletion, you are signed out immediately and your account is deactivated. If you sign in again within 30 days of the request, your account and data are restored. After 30 days, account information, subscription status, and user data stored in Firestore are permanently deleted. The same 30-day period applies to email requests. Accounts with an active paid subscription can request deletion after cancelling the subscription in Google Play and after the subscription period ends.

## 8. Contact

For questions about this policy, please contact:

- **Team**: kybirdlabs Development Team
- **Email**: kybirdlabs@gmail.com

---
**Last Updated**: November 28, 2026
