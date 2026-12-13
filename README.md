# Maamulka Farmashiyaha / Somali Pharmacy Management Android App (APK)

## Astaamaha App-ka (Features)
- **Luqadaha (Languages):** Somali + English (Hal taabasho ku beddel luqadda / 1-tap toggle).
- **Lacagta (Currency):** USD (`$0.00`).
- **Ganacsiga:** Hal Farmashiye (Single Pharmacy, 100% Offline SQLite/Room Database).
- **Barcode Scanner:** Kamarada telefoonka (CameraX + ML Kit Offline Barcode Scanner) si degdeg loogu iibiyo ama loogu diiwaangeliyo daawada.
- **Low Stock Alerts:** Digniin toos ah marka daawadu gabaabsi noqoto.
- **Expiry Alerts:** Digniin marka daawadu dhacayso ama ay u dhowdahay dhicitaan.
- **Daily Profit Report:** Xisaabinta Faa'iidada Maanta (Revenue - Cost = Net Profit in USD).
- **Customer Credit (Deyn):** Diiwaangelinta deynta macaamiisha, haraaga, iyo lacag bixinta.
- **Prescription Records (Rashiitooyinka):** Kaydinta rashiitada bukaanka, dhakhtarka, iyo qiyaasta daawada.
- **Backup & Restore:** Soo saarista (Export JSON) iyo soo celinta (Restore JSON) xogta oo dhan.

---

## Sida Loo Soo Saaro Faylka `.apk` (How to Build the APK)

### Habka 1: GitHub Actions (Kombiyuutar la'aan / Cloud APK Build)
1. Geli faylashan **GitHub Repository** cusub.
2. Guji tab-ka **Actions** -> **Build Pharmacy Management APK** -> **Run workflow**.
3. Marka uu dhamaado (2-3 daqiiqo), soo degso **`Farmashiye-Manager-Android-APK`** (`app-debug.apk`) oo ku shub telefoonkaaga Android.

### Habka 2: Android Studio (PC / Mac)
1. Fur galka `SomaliPharmacyManager_Android_Project` adigoo isticmaalaya **Android Studio**.
2. Sug inta Gradle uu soo dejinayo maktabadaha.
3. Guji **Build > Build Bundle(s) / APK(s) > Build APK(s)** si aad u hesho `app-debug.apk`.
