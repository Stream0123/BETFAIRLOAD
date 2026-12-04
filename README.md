# PhotoHub (GitHub Pages, 100% free)

## Setup
1. github.com par account banao, **New repository** -> naam `photohub`, **Public**.
2. Repository me files upload karo: `index.html`, `photos.json`, `README.md`.
   Phir **Add file -> Create new file**, naam `photos/.gitkeep` likho aur Commit karo (isse photos folder ban jata hai).
3. `index.html` kholo (pencil icon) aur sabse upar `CFG` me `owner` (aapka GitHub username) aur `telegram` (aapka t.me link) badlo. Commit karo.
4. **Settings -> Pages -> Branch: main, folder: / (root) -> Save.** 1-2 minute me link milega: `https://USERNAME.github.io/photohub/`
5. Token banao: GitHub me profile -> **Settings -> Developer settings -> Personal access tokens -> Fine-grained tokens -> Generate**.
   - Repository access: **Only select repositories** -> `photohub`
   - Permissions -> Repository -> **Contents: Read and write**
   - Generate karke token copy karo (sirf ek baar dikhta hai).
6. Apni site kholo -> **Admin Login** -> token paste karo -> upload/delete shuru.

## Dhyan rakho
- Token kisi ko mat do. Ye sirf aapke browser me save hota hai (Logout se hat jata hai).
- Repo public hai, to photos ke links koi bhi khol sakta hai.
- Photos upload se pehle 1600px tak chhoti karke JPEG ban jati hain (animated GIF nahi chalegi).
- Naya upload public site pe 1-2 minute baad dikhta hai (admin ko turant dikhta hai).
