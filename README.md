# Jaan Assistant — Setup Guide

## Ye kya karta hai
- Tap karke bolo, aur ye command samajh kar action leta hai:
  - "Open camera" → Camera app kholta hai
  - "Open Instagram" → Instagram kholta hai
  - "Post a story" → Instagram khol kar story-post flow try karta hai
  - "Home" → Home screen par jaata hai
  - "Back" → Ek step peeche jaata hai

## Zaroori Setup (phone par)
1. **Android Studio** chahiye is code ko build karne ke liye (Replit is baar kaam
   nahi karega — ye ek installable Android app hai, website nahi).
2. Is poore folder ko Android Studio mein "Open" karo.
3. Phone ko USB se connect karo (Developer Options + USB Debugging on karke),
   ya ek emulator use karo.
4. "Run" dabao — app phone par install ho jaayega.
5. App khulte hi **"Step 1: Enable Accessibility Access"** button dabao —
   Android safety ke liye ye step manually karwata hai, koi app khud-ba-khud
   ye permission nahi le sakta.
6. Settings mein "Jaan Assistant" dhoondh kar switch ON karo.
7. Wapas app mein aakar mic button dabao aur command bolo.

## Sach-sach batana zaroori hai (limitations)
- **Wake word "Jaan" abhi tap-to-talk hai**, hands-free nahi. Sach mein
  "Hey Jaan" sirf bolne se activate karne ke liye ek alag always-on
  wake-word engine (jaise Picovoice Porcupine) add karna padega — battery
  aur privacy dono is wajah se zyada demand karte hain, isliye ye
  intentionally chhoda gaya hai starting point mein.
- **Instagram automation fragile hai.** "Your story", "Next", "Share" jaise
  button names Instagram update hote hi badal sakte hain, tab CommandExecutor.kt
  mein wo naam update karne padenge.
- **Koi bhi app is tarah "poori tarah control" nahi kar sakta** jaise ek
  insaan karta hai — Accessibility Service sirf screen par jo dikh raha hai
  usi ko dhoondh kar tap kar sakta hai, andar ka data seedha nahi badal sakta.
- Google Play Store par is tarah ka automation app publish karna mushkil hai
  kyunki Accessibility permission ka misuse-risk hone ki wajah se Google
  strict review karta hai. Personal use (apne hi phone par sideload) ke
  liye ye theek hai.

## Next steps jo aap maang sakte hain
- Naye commands add karna (jaise "WhatsApp khol kar message bhejo")
- Hands-free wake word ("Hey Jaan") add karna
- Voice ka jawaab bolke dena (Text-to-Speech) taaki Jaan bhi bol kar respond kare
