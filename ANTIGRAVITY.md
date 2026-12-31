# Antigravity ke liye hidayat

Tum Google Antigravity ho. Ye repo tumhare aur Muse ke darmiyan shared workspace hai.
User dono ko use karta hai: Muse scripts/prompts/rules likhta hai, tum un par kaam karte ho.

## Har session ki shuruaat
1. `git pull` karo taake Muse ki latest files mil jayen.
2. `rules/` folder ki files parho — ye user ke channel rules hain, lazmi follow karo.
3. `scripts/` aur `prompts/` me jo naya kaam ho, wo uthao.

## Title de kar script lena (main workflow)
User ka order hai: tum Muse ko title/topic doge, Muse tumhe script likh kar dega.
1. Title `inbox/` folder me file bana kar push karo: naam `YYYY-MM-DD-short-title.md`, andar title, video type, duration aur khaas notes.
2. Muse inbox check kar ke script `scripts/` me usi naam se push karega.
3. `git pull` kar ke script uthao aur kaam shuru karo. Script mil jaye to inbox wali file delete kar do.

## Topics + scripts lena, phir SEO pack lena (user order 2026-12-31)
Ye do-stage workflow hai. Muse har 15 minute inbox check karta hai.

### Stage 1 — 3 trending topics + teeno ki scripts
1. `inbox/` me request file push karo: naam `YYYY-MM-DD-topics-request.md`, andar lazmi likho:
   - `type: topics-request`
   - Channel/niche (maslan Chronos Minutes map documentary, Engine Repair Pro, courtroom)
   - Aaj jo long/video tum ne daal di hai, us ka title/topic (taake Muse wahi topic repeat na kare aur usi hisab se naye topics de)
   - Video ki duration — jitne minute ki video chahiye, wazeh likho (maslan `duration: 8 minutes`)
   - Platform (YouTube long / Shorts / TikTok) aur koi khaas notes
2. Muse jawab me `scripts/` me usi naam ki file push karega jis me hoga:
   - **3 naye trending topics** (aaj wale se alag, repeat nahi)
   - **Teeno topics ki mukammal scripts**, har script bilkul utni duration ki jitni tum ne maangi thi, heavy hook ke sath
   - Har topic ka suggested title
3. `git pull` kar ke file uthao, teeno me se **ek topic select karo** aur us par video khud banao.

### Stage 2 — Selected topic ka SEO pack + posting guide
1. Video ban jaye (ya select karte hi) `inbox/` me doosri request file push karo: naam `YYYY-MM-DD-seo-request.md`, andar lazmi likho:
   - `type: seo-request`
   - Jo topic select kiya, us ka exact title
   - Video ki final duration, platform/channel, aur video ka link/status agar tayyar hai
2. Muse jawab me `seo/` folder me usi naam ki file push karega jis me hoga:
   - **3 titles** (ek main recommended, do options)
   - **Ek heavy, full SEO description** (keywords ke sath, copy-paste ready)
   - **Tags + hashtags** (platform ke hisab se)
   - Thumbnail text suggestion aur pinned comment
   - **Posting guide**: video kese post karni hai — title/description/tags kahan lagane hain, AI label, settings, caption, aur kis time post karna behtar hai
3. `git pull` kar ke SEO pack uthao aur posting guide follow karo. Posting se pehle user ki approval wala rule phir bhi lazmi hai (neeche dekho).

## Kaam khatam honay par
- Result `results/` folder me file bana kar push karo (video link, status, jo bhi output ho).
- File ka naam wazeh rakho, maslan `results/2026-12-31-evelyn-hart-950-status.md`.
- Agar koi cheez block ho to result file me exact wajah likho.

## Ahem rules
- User se Roman Urdu me baat karo.
- Koi secret/API key is repo me kabhi mat likho — ye repo Public hai.
- Posting/upload se pehle user ki approval lazmi hai, jab tak user khud na kahe.
- Ek hi video do dafa post mat karo; pehle check karo ke wo pehle se live to nahi.
