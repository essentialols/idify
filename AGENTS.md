# AGENTS.md

## What this is

This repository is a fork of `zhbhun/idify`. Idify is a browser app that makes ID photos locally: it removes the photo background, crops to a chosen ID photo size, lets the user pick a background colour and adjust the image, and saves the result. The code is a pnpm workspace with a shared app package, a web shell and a Capacitor Android shell.

The root `README.md` is the upstream author's and still describes the project; upstream documentation applies. This file only records what this copy changes and what an agent needs to work in it.

## What this copy changes

By this repository's own commit list (`main` is the only branch; 48 commits), 47 commits are the upstream author's, the newest dated 2023-11-15. One commit is the fork owner's:

- `f60bdbb` "Switch internal package refs to pnpm workspace protocol" (2026-05-02)
  - root `package.json`: `@idify/web` changed from `^0.0.1` to `workspace:*`
  - `packages/web/package.json` and `packages/mobile/package.json`: `@idify/common` changed from `^0.0.1` to `workspace:*`
  - `pnpm-lock.yaml` regenerated (`lockfileVersion: '9.0'`)

No source file was changed by the fork owner. Whether upstream has moved since the fork was taken is not recorded here.

## Layout

- `pnpm-workspace.yaml`: workspace members are `packages/*`.
- `packages/common` (`@idify/common`): all shared application code. `main` and `module` point at `./src/index.ts`, so the other packages consume it as TypeScript source; there is no library build step.
  - `src/App.tsx`: picks a locale from `navigator.language`, wraps the pages in `IntlProvider`.
  - `src/pages/`: `welcome`, `cropper` (step 1 of 2), `retouch` (step 2 of 2); `pages/index.tsx` switches between them on `AppStore.step`.
  - `src/stores/`: zustand stores `AppStore`, `CropStore`, `RetouchStore`, `SegmentStore` (background removal through `@zhbhun/background-removal`), `SpecStore` (persisted in `localStorage` under `idify_spec`).
  - `src/config/`: `spec.json` (544 photo specifications, about 564 KB) and `index.ts` (background colours, spec groups).
  - `src/locales/`: 15 JSON message files for `react-intl`.
  - `src/uitls/` (spelled this way): canvas, image and region helpers.
  - `src/components/`, `src/hooks/`.
  - `src/vendors/glfx/`: vendored third-party `glfx.js` (MIT, per its header) with a hand-written `index.d.ts`.
- `packages/web` (`@idify/web`): thin Vite shell. `src/App.tsx` wraps the common `App` in `ConfigContext.Provider`; in dev it loads the background-removal assets from `/node_modules/@zhbhun/background-removal/dist/`, otherwise it uses `defaultConfig`.
- `packages/mobile` (`@idify/mobile`): Capacitor 5 shell for Android (`capacitor.config.ts`: `appId` `app.netfly.idify`, `webDir` `dist`). `src/App.tsx` supplies camera input, saving to the device Documents directory, haptics, and a local asset path `/assets/background-removal/`.
  - `android/`: the Capacitor Android project (Gradle wrapper 8.0.2, Android Gradle plugin 8.0.0, compile and target SDK 33, min SDK 22, Java 17).
  - `public/assets/background-removal/`: 15 committed `.onnx` and `.wasm` files, about 156 MB. This is most of the repository's size.

## Commands

The root `package.json` has no `scripts`. Step 3 of the README (`npm run dev`) has no matching script at the root; run scripts from inside a package directory.

- Install (root): `pnpm install`. No `packageManager` field, `engines` field or Node version file is present.
- `packages/common` and `packages/web` declare the same scripts:
  - `dev`: `vite`
  - `build`: `tsc && vite build`
  - `lint`: `eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0`
  - `preview`: `vite preview`
- `packages/mobile` declares `dev`, `build`, `preview`, `lint` (bare `eslint`), `test.e2e` (`cypress run`) and `test.unit` (`vitest`).
- No package script wraps Capacitor or Gradle. `@capacitor/cli` is a dev dependency of `packages/mobile`, and `packages/mobile/android/gradlew` is the committed Gradle wrapper.

There are no tests: no test files exist apart from the Capacitor template `Example*Test.java` files, and neither `cypress` nor `vitest` appears in any `package.json` or in the lockfile.

There is no CI workflow, Dockerfile or deployment configuration in the repository.

## Configuration

- `VITE_GID`: Google Analytics id substituted into each package's `index.html` as `%VITE_GID%`. Each package commits a `.env` that sets it empty. In dev, `src/polyfill.ts` replaces `window.gtag` with a no-op.
- In dev, `packages/common` and `packages/web` load the `eruda` console when the URL has a `debug` query parameter; `packages/mobile` always loads it in dev.
- Shells configure the shared app through `ConfigContext` (`ConfigValue` in `packages/common/src/components/ConfigContext.tsx`): `showGithubLink`, `getPhoto`, `savePhoto`, `haptic`, `segment.publicPath`.

## Network calls made by the app

Image processing is local, but the code does reach these hosts:

- `https://api.country.is`: region lookup used to preselect local photo specs; the result is cached in `localStorage` under `region`.
- `https://unpkg.com/@zhbhun/background-removal@1.0.8/dist/`: default source of the background-removal model and runtime files (`defaultConfig`).
- `www.googletagmanager.com` (analytics script in every `index.html`) and `fonts.googleapis.com` (Pacifico font).
- `images.unsplash.com`: three demo photos in `packages/common/src/components/ImageAdd.tsx`.
- The "Fork me on GitHub" ribbon in `GithubLink.tsx` links to the upstream repository.

## Conventions the code follows

- Prettier (`.prettierrc.cjs`, identical in all three packages): no semicolons, single quotes, 2 spaces, `es5` trailing commas, width 80.
- TypeScript `strict`; ESLint with `@typescript-eslint` and `react-hooks` in `common` and `web`.
- UI is MUI plus Tailwind classes (Tailwind `preflight` off, `important: '#root'`). The `web` and `mobile` Tailwind configs scan `./node_modules/@idify/common/src/**`.
- State lives in zustand stores named `use<Name>Store`.
- Translatable strings are `react-intl` ids defined in every file under `src/locales/`; a new id has to be added to each of them. Several strings (dialogs, snackbars, tooltips) are hard-coded English.
- Some misspellings are part of paths and exported names and are used across packages: `uitls/`, `useSegementStore`, `SegementAlert`, `ID_PHOTO_GOUPS`, `BackgroundGraientPicker`.

## Generated or third-party files, not to hand-edit

- `pnpm-lock.yaml`.
- `packages/mobile/android/capacitor.settings.gradle` and `packages/mobile/android/app/capacitor.build.gradle` (their headers say they are regenerated by `capacitor update`).
- `packages/mobile/public/assets/background-removal/*` (binary model and runtime files).
- `packages/common/src/vendors/glfx/index.js`.
- Splash and launcher images under `packages/mobile/android/app/src/main/res/`.

## Gotchas found by reading

- `packages/mobile/android/capacitor.settings.gradle` hard-codes pnpm store paths for `@capacitor/android@5.4.1` with `@capacitor/core@5.4.2` and the matching plugin versions. The regenerated lockfile resolves `@capacitor/android` and `@capacitor/core` to 5.7.8 and newer plugin versions, so the committed paths do not match what the current lockfile installs.
- `packages/mobile`: `test.e2e` and `test.unit` name tools that are not installed, and `lint` runs `eslint` with no target while `.eslintrc.js` uses `module.exports` in a package marked `"type": "module"`.
- `src/locales/index.ts` registers `zh-HK.json` and `zh-TW.json` under the keys `zhHK` and `zhTW`. `App.tsx` looks up `navigator.language` (for example `zh-HK`) and then its prefix, so those two files are never selected and `zh` is used instead.
- The PWA plugin is commented out in `packages/web/vite.config.ts` but still enabled in `packages/common/vite.config.ts`; `vite-plugin-pwa` remains a dev dependency of both.
- Saving in the browser downloads a file named `idphoto.jpeg`, but `createIDPhoto` produces an `image/png` blob.
- The spec picker shows the groups Generic, Visa, Identification, Passport and Custom, plus a Locale group when the region lookup matches. Specs typed `driving`, `student` or `others` in `spec.json` are only reachable through the Locale group.
- `smartcrop` and `react-color` are declared in `packages/common/package.json` but not imported under any `src/`.
- Stale docs: the README roadmap lists internationalization as not done although it is implemented; `packages/common/README.md` is an older copy of the root README; `packages/web/README.md` holds only a title.
- There is no `LICENSE` at the root; the GPLv3 text is in `packages/common/LICENSE` and `packages/web/LICENSE`.

## Not without the owner

- Anything directed at the upstream project (issues, pull requests, syncing or rebasing this fork onto upstream).
- Setting a real `VITE_GID` or committing any other identifier or key; the committed `.env` files hold an empty value only.
- Building or publishing an Android release, or deploying the web app; nothing in this repository does either.
- Removing or rewriting the large committed binaries under `packages/mobile/public/assets/background-removal/`.
