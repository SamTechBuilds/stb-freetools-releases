# Installing an STB FreeTools app

## English

1. **Download** the APK from the app's page on https://apps.samtechbuilds.com (Download APK button).
2. **Check the file** — its SHA-256 must match the value on the app page and in the GitHub release:
   - Windows (PowerShell): `Get-FileHash .\unitwise-1.0.0.apk -Algorithm SHA256`
   - macOS / Linux: `shasum -a 256 unitwise-1.0.0.apk`
   - Android: any file manager or checksum app that shows SHA-256.
   If it does not match, delete the file and do not install it.
3. **Allow the install** when Android asks (for your browser or file manager only; you can turn it off afterwards).
4. **Open** the app from your home screen.

**Updating:** download the newer APK and install it over the existing app. Your data stays.

## தமிழ்

1. https://apps.samtechbuilds.com இல் செயலியின் பக்கத்திலிருந்து APK-ஐப் **பதிவிறக்குங்கள்**.
2. கோப்பின் SHA-256 செக்சம், செயலிப் பக்கத்திலும் GitHub வெளியீட்டிலும் காட்டப்பட்டுள்ளதுடன் **பொருந்துகிறதா** எனச் சரிபாருங்கள்.
   பொருந்தவில்லை என்றால், கோப்பை நீக்குங்கள்; நிறுவ வேண்டாம்.
3. Android அனுமதி கேட்கும்போது **நிறுவலை அனுமதியுங்கள்** (உலாவி அல்லது கோப்பு மேலாளருக்கு மட்டும்).
4. முகப்புத் திரையிலிருந்து செயலியைத் **திறங்கள்**.

**புதுப்பித்தல்:** புதிய APK-ஐப் பதிவிறக்கி, இருக்கும் செயலியின் மேல் நிறுவுங்கள். உங்கள் தரவு அப்படியே இருக்கும்.
