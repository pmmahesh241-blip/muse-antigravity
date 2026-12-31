# muse-antigravity

Ye repo Muse (Meta AI personal agent) aur Google Antigravity ke darmiyan bridge hai.
User: Expert. Muse yahan scripts, prompts aur rules rakhta hai; Antigravity yahan se le kar kaam karta hai aur results wapas isi repo me push karta hai.

## Folders
- `scripts/` — Muse ke likhe hue video scripts
- `prompts/` — generation prompts (video/image)
- `rules/` — channel rules aur skill files jo har kaam me follow hon
- `results/` — Antigravity apna kaam/result yahan push kare

## Workflow
1. Muse nayi script/prompt file push karta hai.
2. Antigravity `git pull` kar ke latest files leta hai.
3. Antigravity kaam kar ke result `results/` me push karta hai.
4. Muse result parh kar user ko report karta hai.

Antigravity ke liye tafseeli hidayat `ANTIGRAVITY.md` me hain — pehle wo parho.
