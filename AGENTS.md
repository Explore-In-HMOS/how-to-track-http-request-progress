# How To Track HTTP Request Progress

HarmonyOS smart watch codelab that tracks upload and download progress with the Network Kit `http` module. A vertical `Swiper` has two pages: Upload POSTs a short Lorem Ipsum text and reports progress from `dataSendProgress`; Download streams a file with `requestInStream` and reports progress from `dataReceiveProgress`. Each page has a `ProgressDisplay` (label, percentage, status) and a start button; UI updates are throttled to one every 100 ms and the result is shown as a toast. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`pages/Index`) |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | Network Kit (`http`), Core File Kit (`fileIo`), Basic Services Kit, Performance Analysis Kit, ArkUI (`PromptAction` toast) |
| Permissions | `ohos.permission.INTERNET` |
| Bundle name | `com.hmosdemos.wearable.how_to_track_http_request_progress` |
| Tested on | Huawei Watch 5, emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/common/HttpService.ets` | Singleton with `uploadFile` and `downloadFile`; URL constants, throttle interval |
| `entry/src/main/ets/components/ProgressDisplay.ets` | Progress card (`@Prop` progress, label, status, active flag, emoji) |
| `entry/src/main/ets/pages/Index.ets` | Swiper with the upload and download pages, busy flags so only one transfer runs at a time |
| `entry/src/test/` | Local unit tests for the singleton, page state and progress math |

## Before it runs

- `UPLOAD_URL` and `DOWNLOAD_URL` in `HttpService.ets` are placeholders (`<SERVER_URL_TO_UPLOAD_FILE>`, `<FILE_URL_TO_DOWNLOAD>`). Set them to a server that accepts a `text/plain` POST and to a file large enough to show progress.
- The download only opens a temp file in `cacheDir` (`download_temp_<time>.zip`); no `dataReceive` handler writes the response body into it, so the saved file stays empty. Add one if the file content matters.
- The watch needs internet access.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit real server URLs with credentials; keep the placeholders in the repo.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
