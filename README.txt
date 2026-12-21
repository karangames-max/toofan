TOOFAN YUDH - APP PACKAGE (v2: 30 levels, hangar, rewarded ads)

Files: index.html (game), manifest.json, sw.js, icon-192.png, icon-512.png, privacy.html

1) HOSTING (zaroori pehla kadam)
   Poora folder Netlify Drop / GitHub Pages / Cloudflare Pages par daalo. Link https hona chahiye.
   privacy.html ka link bhi aapka privacy policy URL banega. Usme [placeholders] bharo.

2) PHONE PAR INSTALL
   Android Chrome: link kholo > menu > "Install app". iPhone Safari: Share > "Add to Home Screen".

3) PLAY STORE (APK/AAB)
   - pwabuilder.com par hosted link daalo > Package for stores > Android. Signing key sambhal kar rakho.
   - Play Console account banao, app upload karo, privacy policy URL aur age rating bharo.

4) ASLI ADS LAGANA
   index.html mein search karo: REWARDED_AD_HOOK. Apna ad SDK jodkar jab user poora ad dekh le tab onReward() bulao,
   warna onSkip(). Jab tak ye nahi karoge, game mein sirf demo ad chalega aur koi kamai nahi hogi.
   Web par AdSense for Games, Android app mein AdMob (Capacitor plugin) jaise options dekho.
   Ad lagane ke baad privacy.html mein ad network ka naam aur link bharo.
