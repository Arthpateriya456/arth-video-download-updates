# arth-video-download-updates

ARTH VIDEO DOWNLOAD ke in-app updates ki hosting jagah hai ye.
Bilkul `arth-posting-software-updates` repo jaisa system hai.

## Is repo mein kya hai

- `update.json` — update ki jaankari (version, download link, notes, sha256).
  Software launch par + har 30 minute mein ye file check karta hai:
  `https://raw.githubusercontent.com/Arthpateriya456/arth-video-download-updates/main/update.json`
- `arth-video-download-update-v1.1.1.zip` — chhota update package
  (sirf `resources/app.asar`). Software ise download karke sha256 verify
  karta hai, phir band hokar update lagata hai aur apne aap on ho jata hai.

## Naya update kaise dein (team ke liye)

1. Naya version banao, uska `resources/app.asar` lo.
2. Zip banao jisme sirf `resources/app.asar` ho, naam:
   `arth-video-download-update-vX.Y.Z.zip`
3. Zip ka sha256 nikalo.
4. Is repo mein zip upload karo aur `update.json` mein version, url,
   notes aur sha256 badal do.
5. Bas — users ke software mein apne aap window khulegi:
   **"Hamari team ki side se aapko update diya ja raha hai"** + Update button.

Dhyan do: update zip mein sirf `resources/app.asar` hona chahiye, kuch aur
hoga to software safety ke liye update rok dega. yt-dlp/ffmpeg badalna ho
to poora naya software dena padega (update zip sirf code badalta hai).

## Abhi wala version

v1.1.1 — lambe-naam (Windows long-path) fix: Facebook reels ke lambe
hashtag wale naam se file hi nahi ban pa rahi thi (292-char path).
Ab naam budget se chhota + saaf (hashtags/stats hatakar), long-path par
chhote naam se auto-retry, aur Failed page par RETRY ALL button.
v1.1.0 — channel folder system + team update system.
