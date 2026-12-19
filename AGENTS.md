# GoalPulse

HarmonyOS smart watch football companion. A Lottie splash routes to onboarding (pick country, league and favorite team), a local login/register screen, then a dashboard grid with My Team (team info, standings, squad, coach, news), The Live Match (live score and events in an `ArcSwiper`/`ArcList`), League Fixture (last and next weeks, match statistics) and Profile. Match data comes from API-Football and team news from newsdata.io over Remote Communication Kit; kick-off reminders use the reminder agent and live match events (goals, cards, VAR) are pushed as notifications. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `Navigation` with a `routeMap` builder, view models per page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Remote Communication Kit (`rcp`), Notification Kit, Background Tasks Kit (`reminderAgentManager`), ArkData (`preferences`), ArkUI (`ArcList`, `ArcSwiper`, `ArcButton`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.PUBLISH_AGENT_REMINDER`, `ohos.permission.GET_NETWORK_INFO` |
| OHPM packages | `@ohos/lottie` ^2.0.20 (root `oh-package.json5`) |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | Entry page: `Navigation` host, route map, starts `NotificationViewModel.getData()` |
| `pages/splash/`, `onboarding/`, `login/`, `dashboard/`, `favorite_team/`, `live/`, `fixture/`, `profile/` | One folder per screen; `fixture/` also holds `MatchStatisticsPage.ets` |
| `components/` | Reusable views: standings, squad, team info, news, last/next week, score cards, `UniversalList` |
| `viewmodels/` | Page logic; `NotificationViewModel` schedules reminders and the live-event ticker |
| `repository/AppRepository.ets` | All API calls (`fixtures`, `leagues`, `countries`, `teams`, `coachs`, `standings`, `players/squads`, news `api/1/latest`) |
| `services/RcpService.ets` | `rcp` session with base address and the `x-apisports-key` header |
| `services/NotificationService.ets` | Polls a live fixture and publishes new events as notifications |
| `services/PreferencesService.ets`, `common/utils/Constants.ets` | `userPref` store and keys (user, team, league, onboarding flag); base URLs |
| `models/` | API response types per endpoint and UI models |
| `animation/football.json` | Splash Lottie animation |

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `YOUR_API_KEY_HERE` (header `x-apisports-key`) | `services/RcpService.ets` | API-Football key (`v3.football.api-sports.io`) |
| `YOUR_API_KEY_HERE` (`apikey` query) | `repository/AppRepository.ets`, `fetchFavTeamNewsWithPage` | newsdata.io key |

- Team lists and standings are requested for season 2024 (`OnboardingViewModel.ets`, `FavoriteViewModel.ets`); free API-Football plans limit which seasons answer.
- The README warns that the models may need updating to the current API responses.
- The reminder `wantAgent.pkgName` is hard-coded to `com.hmosdemos.wearable.goal_pulse`; change it with the `bundleName`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (pulls `@ohos/lottie`).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch with internet access. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep the `YOUR_API_KEY_HERE` placeholders; never commit real API keys or signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
