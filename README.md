# Faithful GitHub Actions canary

This canary uses the real `autopilot-conflicts.yml` and `autopilot-conflicts.js` from `dotnet/maui` (only the repository guard is changed to this canary repo), and the verbatim checkout, install-SDK, provision, and config run blocks extracted from `maui-expert-autopilot.lock.yml` (f94f791). Dummy secret only; no production target.
