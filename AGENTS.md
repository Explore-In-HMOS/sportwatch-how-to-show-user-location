# Show User Location Lite

SportWatch codelab that shows the current latitude and longitude. One page subscribes to location changes with `@ohos.geolocation` when it opens and unsubscribes when it closes. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 4.0.0(10), target and compatible (`build-profile.json5`) |
| System modules | `@ohos.geolocation` (`on` and `off` for `locationChange`) |
| Permissions | `ohos.permission.LOCATION`, with the reason text in `string.json` (`reason_description`) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list, permission |
| `entry/src/main/syscap.json` | Adds the `SystemCapability.Location.Location.*` capabilities for the build |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Request settings, subscribe, unsubscribe, `locationChange` handler |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Latitude and longitude text |
| `entry/src/main/js/MainAbility/i18n/` | Template strings (`hello`, `world`); not used by the page |

## Before it runs

- Turn on location on the watch and allow the location permission for the app.
- Test with a clear view of the sky; the first position can take a while.

## How location updates work

- `requestInfo` sets `priority: 0x201`, no minimum time or distance between updates, and no accuracy limit.
- `on` and `off` get the same function reference (`this.locationChange`). Keep it that way, or the unsubscribe has no effect.
- The page is empty until the first fix arrives. There is no error, timeout or "location off" message.
- Keep `syscap.json`: it declares the location capabilities for the `liteWearable` device type.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Set it up under File > Project Structure > Signing Configs before installing on a watch.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. A real position needs a physical SportWatch. Setup: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator), [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components.
- Always unsubscribe in `onDestroy`; the subscription keeps positioning active.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of text in `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
