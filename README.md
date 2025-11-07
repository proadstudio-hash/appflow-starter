# Appflow Starter (Ionic React + Vite + Capacitor 7)

This repository is a minimal starter to test GitHub → Ionic Appflow → iOS builds.

## Local development
1. Install Node 20+ (LTS recommended).
2. Install deps and run dev server:
   ```bash
   npm ci
   npm run dev
   ```
3. Open the URL printed by Vite.

## Production build
```bash
npm run build
```

## Optional (local iOS)
```bash
npx cap add ios
npx cap sync ios
```
Then open the Xcode workspace under `ios/`.

## Appflow
- Connect this GitHub repo to Appflow.
- Add iOS signing (certificate + provisioning profile).
- Run a Native iOS build.

## Notes
- `public/data/sample.json` and `public/sample.html` are bundled and loaded by the app.
- Ensure your Apple provisioning profile Bundle ID matches `capacitor.config.ts` appId.
