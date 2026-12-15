# Support & FAQ

Common setup notes for sideloaded **k2gram** builds (`v1.6.1`).

## How do I enable k2-AI?
1. Open **k2gram Settings -> k2-AI**.
2. Create an API key in Google AI Studio (`aistudio.google.com/apikey`) and paste it into **API Key** (stored locally in iOS Keychain).
3. Select a Gemini model under **Model**, configure **Persona** / **Knowledge Base** if needed, and verify with **Test Reply**.
4. Enable the main toggle and choose target threads (`Inbox`, `Requests`, `Groups`) plus reply **Cooldown**.

## Why do I get logged out on other sideloaded IPAs?
Re-signed IPAs without the original App Group entitlements fail to read shared container defaults or Keychain access groups. `k2gram v1.6.1` includes `K2SideloadFix` to mirror App Group `NSUserDefaults` locally and persist tokens safely.

## Questions & Troubleshooting
Open a thread in **[Q&A Discussions](https://github.com/ali-hafod/k2gram-releases/discussions/categories/q-a)** rather than issues.
