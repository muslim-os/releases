# Muslim OS releases

Android APKs for the Muslim OS apps. This repo holds releases only, no source code.

Download the latest build of any app from [muslimos.org](https://muslimos.org), or from the [Releases](https://github.com/muslim-os/releases/releases) page here.

## Format

- One release per app version, tagged `<app>-v<version>`, for example `salah-v0.3.0`.
- One `.apk` asset per release, named `<app>-<version>.apk`.
- App slugs: `launcher`, `account`, `store`, `salah`, `quran`, `calendar`, `fasting`, `money`, `tahara`, `nikah`.
- Drafts and pre-releases are not shown on the website.

The website reads this repo's releases and turns the newest version of each app into its Download button.

## Publishing

From the root `muslim-os` repo, with the gh CLI signed in:

```sh
scripts/publish-apk.sh salah 0.3.0 path/to/app-release.apk "What's new"
```
