AUNG HTIKE RECAP AI — Android Studio Project (Prototype v0.1.0)

ဒီ ZIP သည် APK မဟုတ်သေးပါ။ Android Studio ဖြင့် APK ထုတ်ရန် Source Project ဖြစ်သည်။

ပါဝင်ပြီးသော အလုပ်လုပ်နိုင်သည့် အပိုင်းများ
- ခရမ်းရောင် Dark UI / Menu Navigation
- Gemini API Key နှင့် Model ထည့်သွင်းသိမ်းဆည်းခြင်း (ဒီဖုန်း၏ WebView local storage)
- Transcript / ဇာတ်လမ်းစာသားမှ မြန်မာ Recap Script ဖန်တီးခြင်း (Gemini generateContent REST)
- စာသားမှ အချိန်အကြမ်းဖျင်းပါ SRT ဖန်တီးပြီး Download လုပ်ခြင်း
- ဖုန်းတွင် ရရှိနိုင်သော Text-to-Speech ဖြင့် စာသားဖတ်ပြခြင်း
- Script ကို Copy / ပြင်ဆင်ခြင်း

မပါသေးသော / နောက်အဆင့်လိုအပ်သော အပိုင်းများ
- MP4 ကို အပြည့်အဝ Upload/Analyze လုပ်ပြီး Scene Detection၊ Auto Clip Split
- Burmese AI voice audio file export၊ character-by-character multi-speaker dubbing
- Background music/SFX ကို မပျက်စေဘဲ dialogue replacement
- Video download / URL မှ video extraction
- Cloud storage / user accounts

APK ထုတ်ရန်
1. Android Studio ကို ကွန်ပျူတာတွင်ဖွင့်ပါ။
2. Open ကိုနှိပ်ပြီး ဒီ folder (AungHtikeRecapAI) ကိုရွေးပါ။
3. Gradle Sync ပြီးအောင်စောင့်ပါ။
4. Build > Build Bundle(s) / APK(s) > Build APK(s) ကိုနှိပ်ပါ။
5. APK ကို app/build/outputs/apk/debug/app-debug.apk တွင်ရနိုင်သည်။

သတိပြုရန်
- API Key ကို မည်သူ့ကိုမျှ မမျှဝေပါနှင့်။ Shared/public APK ထဲတွင် ကိုယ်ပိုင် key ကို hard-code မလုပ်ပါနှင့်။
- Gemini API အသုံးပြုမှုသည် Google ၏ လက်ရှိ quota၊ model availability နှင့် billing စည်းမျဉ်းများအပေါ် မူတည်သည်။
- Recap feature သည် လက်ရှိတွင် Transcript/Text ကို input အဖြစ်လိုအပ်သည်။ Video ကို တိုက်ရိုက်နားထောင်/ခွဲခြမ်းစိတ်ဖြာသည့် feature မဟုတ်သေးပါ။
