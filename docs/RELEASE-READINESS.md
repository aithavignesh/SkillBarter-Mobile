# SkillBarter Mobile — Release Readiness

Audit date: 2026-12-04

A passing JavaScript bundle export is not a signed installable app, a live-device acceptance test, or proof of store readiness. This document separates verified repository and CI evidence from remaining release gates.

## 1. App identity and EAS configuration

Verified from the current `development` branch:

| Setting | Android | iOS |
|---|---|---|
| App name | SkillBarter | SkillBarter |
| Application identifier | `com.skillbarter.mobile` | `com.skillbarter.mobile` |
| URL scheme | `skillbarter://` | `skillbarter://` |
| Expo SDK | 52 | 52 |
| React Native | 0.76.9 | 0.76.9 |
| New Architecture | Enabled | Enabled |
| Tablet support | N/A | Enabled |

The Expo project is linked in `app.json`: `extra.eas.projectId` is configured and the Expo owner is `vigneshaitha`. The earlier claim that the project ID was missing is stale and is no longer a release blocker.

## 2. Build profiles

Verified from `eas.json`:

- **development:** internal distribution, development client enabled, API URL `http://10.0.2.2:4000/api/v1`.
- **preview:** internal distribution, Android APK, API URL `https://skillbarter-next-api-staging.onrender.com/api/v1`.
- **production:** Android App Bundle, physical iOS build, API URL `https://api.skillbarter.com/api/v1`.

## 3. Latest repository and CI evidence

Mobile repository: `aithavignesh/SkillBarter-Mobile`  
Branch: `development`  
Latest verified merge commit: `8c49912a0621f94118020e22ce33d9ff4665fc46`  
Merged PR: [#12 — harden staging auth verification and refresh release evidence](https://github.com/aithavignesh/SkillBarter-Mobile/pull/12)  
Post-merge Mobile CI run: [47290534829](https://github.com/aithavignesh/SkillBarter-Mobile/actions/runs/47290534829) — completed successfully.

The merged PR updates `tests/liveStagingVerification.test.ts` and this release-readiness document. The test now supports an environment-provided staging URL and optional expected commit, avoids logging authentication response bodies, retains rotated refresh tokens, and checks refresh-token replay and logout revocation. The test remains opt-in; the live staging test itself has **not** been run.

The post-merge CI run passed the Mobile CI workflow. This verifies the repository's automated checks, not a signed EAS build or a real-device acceptance journey.

Website staging API repository: `aithavignesh/SkillBarter-Next`  
Staging branch: `development`  
Latest verified live Render deployment: `8a80660c53ab18dd1d03f7e7b8428ac0c06b223f`  
Render deploy result: succeeded and live on 2026-12-02.

The website CI and browser accessibility/staging-smoke workflows previously passed on that exact commit. This does not prove a signed mobile build or a full authenticated mobile-device journey.

## 4. Remaining release blockers

1. **Expo account authorization and cloud builds:** the project ID is configured, but an authorized Expo CLI session or CI `EXPO_TOKEN` and successful EAS cloud build have not been verified.
2. **Render configuration drift:** the live staging service currently reports an empty health-check path and commit-triggered auto-deploy. The repository `render.yaml` specifies `/api/v1/ready` and `checksPass`. The service configuration has not been changed; reconcile it through a reviewed Render Blueprint plan before applying infrastructure changes.
3. **Authenticated staging acceptance:** the live staging authentication suite is opt-in via `TEST_LIVE_STAGING=true`; it is not run by normal Mobile CI. The suite creates a synthetic staging account, so run it only against staging and account for that test record. It must not be pointed at production.
4. **Real-device validation:** install and test preview builds on real Android and iOS devices, including signup, login, email verification, onboarding, session restoration, notifications, discovery, exchange requests, scheduling, messaging, completion, reviews, blocking, and reporting.
5. **Database network policy:** Atlas currently has a single `0.0.0.0/0` access-list entry. Restrict it only after the actual Render staging outbound egress range or a supported private networking arrangement is verified. Do not use Render's inbound service allow-list as evidence of Atlas outbound addresses. No Atlas access-list change has been made.
6. **Store accounts and signing:** Google Play Console and Apple Developer account access, signing credentials, store identifiers, and submission permissions have not been verified.
7. **Privacy and store declarations:** verify the live privacy policy, support URL, data-safety disclosures, age/content rating, and permission justifications before submission.
8. **Permissions review:** confirm that every Android and iOS permission is required by current app functionality and target SDK policies; remove unused permissions.

## 5. Verification commands

Run locally:

```bash
npm ci
npm run typecheck
npm run lint
npm test
npx expo export --platform android
npx expo export --platform ios
```

After Expo authentication is available:

```bash
eas build --platform android --profile preview
eas build --platform android --profile production
eas build --platform ios --profile production
```

The preview profile targets the staging API. Do not distribute preview builds until staging readiness, CORS, and authenticated client connectivity are verified.

## 6. Release status

**Status: development CI passes after PR #12; signed EAS builds, live staging authentication, real-device acceptance, store readiness, Render configuration reconciliation, and Atlas network restriction remain outstanding.**

The EAS project ID is already configured. Do not report the mobile app as store-ready based only on CI or Expo bundle exports.
