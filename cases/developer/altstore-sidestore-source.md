# Subscribe to Minis Self-Signed IPAs via an AltStore / SideStore Source

> Add one source URL in AltStore or SideStore, then install and update the official self-signed Minis IPA from inside the app — no manually downloading a 135 MB IPA and re-signing it every release.

---

## 🎯 Pain Point

Minis publishes self-signed iOS IPAs on GitHub Releases for people who sign apps with their own Apple ID. Installing one manually means downloading the IPA to a computer, getting it onto the phone, sideloading it, and repeating the whole process for every update — and the downloaded file gives you no hint when a newer build exists.

AltStore and SideStore already solve this for other apps: a *source* is a small JSON index that the app refreshes in the background, showing install/update buttons right in the store UI. No official Minis source existed, so this case documents a community-maintained one.

## 💡 What It Does

A community source ([kvoon3/openminis-altstore-source](https://github.com/kvoon3/openminis-altstore-source)) indexes the official Minis iOS IPAs published in [OpenMinis/OpenMinis releases](https://github.com/OpenMinis/OpenMinis/releases). The IPA files themselves are never re-hosted — every download URL in the source points straight at the official GitHub Release assets.

- **group-jit variant (default source):** includes widgets, the share extension, and the file provider. This is the variant the official release notes recommend for a free Apple ID via AltStore/SideStore. It has no iCloud sync, HealthKit, HomeKit, Weather, NFC, or push.
- **basic-jit variant (fallback source):** main app only, the least likely to fail. Use it if the group build crashes on launch.

Both variants share the same bundle ID (`com.openminis.app`), so subscribe to one or the other — installing both fights over the same app slot.

## 🛠 Skills Needed

| Skill | Purpose |
|-------|---------|
| None (built-in) | AltStore or SideStore handles subscribing, signing, and refreshing |

## 📋 How to Use

1. Install [AltStore](https://altstore.io) or [SideStore](https://sidestore.io) on your iPhone/iPad and sign in with your own Apple account (standard sideloading setup).
2. On the phone, open the one-tap link for your installer:
   - AltStore: `altstore://source?url=https%3A%2F%2Fraw.githubusercontent.com%2Fkvoon3%2Fopenminis-altstore-source%2Fmain%2Fsource.json`
   - SideStore: `sidestore://source?url=https%3A%2F%2Fraw.githubusercontent.com%2Fkvoon3%2Fopenminis-altstore-source%2Fmain%2Fsource.json`
   - Or paste the plain URL below into **Sources → Add** inside the app.
3. Open the **Browse** tab, find **Minis**, and tap **Get**.
4. AltStore/SideStore downloads the official IPA, verifies its checksum and declared permissions, signs it with your certificate, and installs it.
5. For the `basic-jit` fallback instead, use `https://raw.githubusercontent.com/kvoon3/openminis-altstore-source/main/source-basic.json` as the source URL.

**Subscribe URL (group-jit):**

```
https://raw.githubusercontent.com/kvoon3/openminis-altstore-source/main/source.json
```

## 💬 Example Prompt

No Minis prompt is needed — this is an installation step, done in AltStore/SideStore before Minis runs. The closest equivalent is the one-tap link above.

## 📤 Expected Output

Minis appears in your AltStore/SideStore browse tab with its icon, version `1.17 (16)`, and release notes. Tapping **Get** installs it signed with your Apple ID; when a newer official IPA is indexed in the source, an **Update** button appears automatically after the next source refresh.

## ⚙️ Configuration / Requirements

- [ ] iPhone or iPad on iOS 16.0 or later
- [ ] AltStore (with AltServer) or SideStore installed and signed in with your own Apple account
- [ ] ~135 MB of free space for the first download
- [ ] (Optional) [StikDebug](https://github.com/StephenDev0/StikDebug) on iOS 26+ if you want the JIT enabled — the indexed IPAs are the `-jit` builds; without a JIT host they still run the standard way

## 💡 Tips & Variations

- **Before first install or switching variants, export a backup from your existing Minis.** Per the official release notes, a changed bundle ID or signing method is a different app with non-transferable data.
- **Wait — when will this source show a new version?** The source is updated by hand when Minis publishes a new iOS release (version, build, size, and SHA-256 are all pinned to the exact official asset, and the declared privacy/entitlement permissions are extracted from the IPA itself so AltStore's install-time permission check passes). Refresh the source in AltStore/SideStore after an update lands.
- **Paid certificate or TrollStore?** Those signing methods support more capabilities, so the official `full` and `trollstore` IPAs from the GitHub release are the right builds for you — they are deliberately not in this source, which targets free-Apple-ID signing.
- **Is this official?** No — it is a community index maintained by [@kvoon3](https://github.com/kvoon3). It only ever links to official release assets and re-hosts nothing; the source repo's README documents how each field is verified.

## 👤 Author

Submitted by: [@kvoon3](https://github.com/kvoon3)

## 📅 Last Verified

2026-12 — source JSON validated against the AltStore 2.x and SideStore 0.6.x parsers and install-time permission verification logic, with version/build/size/SHA-256 checked against the downloaded official IPAs and the release's SHA256SUMS.txt; live source and icon URLs confirmed reachable.
