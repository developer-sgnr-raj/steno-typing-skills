# Steno Typing Skills - Official Download & Auto-Update Portal

Desktop Typing & Shorthand (Steno) examination software by **Ramesh Chouhan Sir, Sriganganagar**.

- Download Setup (.exe): https://github.com/developer-sgnr-raj/steno-typing-skills/releases/latest/download/Steno_Typing_Skills_Setup_v2.0.exe
- Download Page: https://developer-sgnr-raj.github.io/steno-typing-skills/

## Upload Checklist on GitHub (for Owner)
1. Upload `index.html`, `home_banner.jpg`, and `version.json` to the `main` branch of `developer-sgnr-raj/steno-typing-skills`.
2. In **Settings -> Pages -> Source**, select **Deploy from a branch -> main / (root)** -> **Save** to make the live Download Page active at `https://developer-sgnr-raj.github.io/steno-typing-skills/`.
3. Go to **Releases -> Create a new release** (Tag `v2.1.0`), attach:
   - `Steno.jar`
   - `Steno_Typing_Skills_Setup_v2.0.exe`
   - `Steno_Typing_Skills_Setup_v2.0.zip`
   and click **Publish release**.
4. For future updates (`v2.1.1+`): publish a new Release with the new `Steno.jar` & `Setup.exe`, then update `"latest_version": "2.1.1"` in `version.json` on `main`. Every installed app will show the 1-click Auto-Update dialog automatically!
