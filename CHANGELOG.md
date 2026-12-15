# Changelog

All notable binary releases for `k2gram-releases`.

## v1.6.1 (2026-12-02)
- Base target: Instagram `v454.0.0` (`k2gram.ipa`, 380,756,802 bytes)
- Added unified foreground + background sideload notification engine (`K2SideloadPushEngine`) with E2EE / Instamadillo DM message hook support
- Fixed re-signed sideload session logout on relaunch by redirecting App Group `NSUserDefaults` and adding Keychain vault fallback (`K2SideloadFix`)
- Added DM Voice Changer recorder and ElevenLabs integration
- Added Blocked Profile viewer, Stealth / Spin View tools, and binary string hardening
