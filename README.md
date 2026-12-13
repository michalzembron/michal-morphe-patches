# Michal Patches

Patches for use with [Morphe](https://github.com/MorpheApp/morphe-manager).

## ❓ About

Google News opens articles in your own browser (for example Brave) through Custom Tabs instead
of its in-app WebView, so the browser's ad blocking and extensions apply. Sign-in works through
MicroG (GmsCore), and the patched app installs next to the stock Google News.

### How to use these patches

Click the button below, or manually add this repo url to Morphe Manager: https://github.com/michalzembron/michal-morphe-patches

<a href="https://morphe.software/add-source?github=michalzembron/michal-morphe-patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

Requirements:

- [MicroG (GmsCore)](https://github.com/MorpheApp/MicroG-RE/releases/latest) installed, for Google sign-in.
- A browser with Custom Tabs support set as the default browser. Without one, articles open in the app as before.

## 🩹 Patches list

<!-- PATCHES_START -->

<!-- Do not modify this section by hand. The patch list is generated when release.yml creates a new release. -->

#### A list of the patches will be shown here after the first release.

<!-- PATCHES_END -->

## 🧑‍💻 Development

Based on [morphe-patches-template](https://github.com/MorpheApp/morphe-patches-template).

- Build locally with `./gradlew buildAndroid`. The patches file is `patches/build/libs/patches-*.mpp`.
- Check the patches against app versions with `./gradlew verifyPatches -Papks="a.apk;b.apk"`. It applies every patch to each APK
  and fails if one fails. Add a version to the compatible versions only after it passes and works on a device.
- Use [semantic commit](https://kapeli.com/cheat_sheets/Semantic_Commits.docset/Contents/Resources/Documents/index) messages:
  `feat:` and `fix:` create a release, `chore:` does not. Commits to `dev` create pre-releases, commits to `main` create releases.
- Do not create releases or edit `patches-list.json`, `patches-bundle.json`, `PATCHES.md` or `CHANGELOG.md` by hand; `release.yml` does that.

## 📜 License

Michal Patches are licensed under the [GNU General Public License v3.0](LICENSE). See [NOTICE](NOTICE) for third-party work.
