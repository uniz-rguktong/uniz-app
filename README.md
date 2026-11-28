# UniZ Android (`uniz-app`)

Dedicated repository for **future native Android application development** (Kotlin / Jetpack Compose) for the **UniZ — RGUKT Ongole** campus ecosystem.

![UniZ Portal](https://raw.githubusercontent.com/uniz-rguktong/.github/main/profile/uniz.webp)

## Ecosystem Layout

Only two product repositories live under [`uniz-rguktong`](https://github.com/uniz-rguktong) (plus [`.github`](https://github.com/uniz-rguktong/.github) for organization profile metadata):

| Repository | Purpose |
| :--- | :--- |
| **[uniz-master](https://github.com/uniz-rguktong/uniz-master)** | Platform monorepo (microservices gateway, PostgreSQL/Redis stack, VitePress docs, portal, college site, and current TWA) |
| **[uniz-app](https://github.com/uniz-rguktong/uniz-app)** | Native Android client development (clean slate for Kotlin / Jetpack Compose) |

## Live Production Endpoints

- **Portal:** [`https://uniz.rguktong.in`](https://uniz.rguktong.in)
- **Gateway API Base:** [`https://api-uniz.rguktong.in/api/v1`](https://api-uniz.rguktong.in/api/v1)
- **API Reference Docs:** [`https://api-uniz.rguktong.in/docs`](https://api-uniz.rguktong.in/docs)
- **College Website:** [`https://rguktong.in`](https://rguktong.in)

## Current Android Release (TWA)

While native Android development is planned here, the current Android client (`in.rguktong.uniz`) is a Trusted Web Activity maintained in [`uniz-master/apps/uniz-android-twa`](https://github.com/uniz-rguktong/uniz-master/tree/main/apps/uniz-android-twa):

- **Direct APK:** [`https://uniz.rguktong.in/download/uniz.apk`](https://uniz.rguktong.in/download/uniz.apk)
- **Play Store Guide:** [`docs/ops/PLAY_STORE_DEPLOY.md`](https://github.com/uniz-rguktong/uniz-master/blob/main/docs/ops/PLAY_STORE_DEPLOY.md)
