SHAJ AI VIDEO STUDIO — ANDROID STARTER PROJECT
==============================================

இந்த ZIP ஒரு Android Studio starter project. இது இப்போது prompt, style,
video aspect ratio தேர்வு, reference image தேர்வு, மற்றும் video brief share
செய்யும் வசதிகளை கொண்டுள்ளது.

முக்கியமான வரம்பு:
இந்த build-ல் உண்மையான AI Text-to-Video / Image-to-Video generation இன்னும்
இணைக்கப்படவில்லை. AI video generation-க்கு ஒரு provider API, அதன் அனுமதி,
API key மற்றும் server-side பாதுகாப்பான backend தேவை. API key-ஐ Android app
உள்ளே நேரடியாக வைக்கக்கூடாது. Free tier கிடைக்கும் என்று provider உறுதி
செய்யாவிட்டால் அதை free என்று விளம்பரப்படுத்தக்கூடாது.

BUILD செய்வது:
1. Windows laptop-ல் Android Studio install செய்யவும்.
2. இந்த ZIP-ஐ extract செய்யவும்.
3. Android Studio > Open > extracted SHAJ_AI_Video_Studio folder.
4. Gradle sync முடியும் வரை காத்திருக்கவும்.
5. Run button மூலம் emulator அல்லது Android phone-ல் test செய்யவும்.

AAB உருவாக்க:
1. Build > Generate Signed Bundle / APK.
2. Android App Bundle தேர்வு செய்யவும்.
3. புதிய upload keystore உருவாக்கி பாதுகாப்பாக backup எடுக்கவும்.
4. Release AAB உருவாக்கவும்.
5. Play Console-ல் upload செய்யவும்.

Play Store-க்கு வெளியிடுவதற்கு முன் கட்டாயமாக செய்ய வேண்டியவை:
- உண்மையான AI generation backend இணைத்தல் மற்றும் test செய்தல்.
- Privacy Policy-ஐ உண்மையான data handling-க்கு ஏற்ப வெளியிடுதல்.
- Data Safety form, content rating, target audience, app access ஆகியவற்றை
  சரியாக நிரப்புதல்.
- Store listing icon, screenshots, feature graphic, description சேர்த்தல்.
- Google Play Console-ன் தற்போதைய testing மற்றும் verification விதிகளை பூர்த்தி செய்தல்.

Package: com.shaj.aivideostudio
Version: 1.0.0 (versionCode 1)
Min Android: 8.0 (API 26)
Target SDK: 35
