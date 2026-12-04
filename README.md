<p align="center"><sub><b>English</b> · <a href="README.es.md">Español</a></sub></p>

<p align="center">
  <img src="icon.png" width="128" height="128" alt="wippey app icon">
</p>

<h1 align="center">wippey</h1>

<p align="center"><b>A cleaning mode for your Mac.</b><br>
Wipe your screen, keyboard and trackpad without clicking or typing anything by accident.</p>

<p align="center">
  <a href="https://github.com/rinconello/wippey-releases/releases/latest/download/wippey.dmg"><b>⬇️ Download wippey</b></a>
  &nbsp;·&nbsp;
  <a href="https://buy.polar.sh/polar_cl_gAmubJvNBKRfg1op2bp6yzMG4uUR1xIAco6G80aPfd1"><b>🔑 Get a license</b></a>
  &nbsp;·&nbsp;
  <a href="https://polar.sh/rinconello/portal">Recover your license</a>
</p>

<p align="center"><sub>Requires macOS 15 Sequoia or later · Apple silicon and Intel</sub></p>

---

## Install

1. **Download** [`wippey.dmg`](https://github.com/rinconello/wippey-releases/releases/latest/download/wippey.dmg) (always the newest version).
2. **Open** the DMG and **drag wippey to Applications**.
3. **Open wippey** from your Applications folder.

### The first time: "Apple could not verify wippey"

wippey isn't notarized by Apple yet (that needs a paid Apple developer membership; sales of wippey are funding it). Until then, macOS asks you to confirm the first time you open it. Do **one** of these, once:

**Option A: System Settings (no Terminal)**

1. Try to open wippey, then click **Done** on the warning.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the message about wippey and click **Open Anyway**.
4. Enter your Mac password and click **Open**.

**Option B: Terminal**

Open **Terminal** (search "Terminal" in Spotlight), paste this and press Return:

```bash
xattr -dr com.apple.quarantine /Applications/wippey.app
```

Then open wippey normally. This only removes the "downloaded from the internet" mark from wippey itself; it doesn't change any setting on your Mac.

## Activate

wippey asks for your **license key** the first time it opens. You'll find it on the order confirmation page, in your email and in your [customer portal](https://polar.sh/rinconello/portal).

wippey also needs the **Accessibility** permission so it can briefly pause your keyboard and trackpad while you clean. Your keystrokes are never recorded or stored.

## Updates

wippey checks for new versions on its own. When one is out, click **Update Now** inside the app: it downloads, installs and restarts itself. You won't have to do the steps above again.

All versions are listed on the [Releases](https://github.com/rinconello/wippey-releases/releases) page.

## Need help?

- **Lost your key or moving to a new Mac?** Use your [customer portal](https://polar.sh/rinconello/portal). In wippey, go to Settings → License → **Deactivate** on the old Mac first.
- **Questions or problems?** [rinconello.com](https://rinconello.com)

---

<p align="center"><sub>One purchase. Lifetime access. Made by <a href="https://rinconello.com">rinconello</a>.</sub></p>
