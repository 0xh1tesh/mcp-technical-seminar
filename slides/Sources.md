# MCP Technical Seminar — Sources and evidence

## How to read a finding

The three local app archives are the primary evidence. The counts below were checked against these specific files. Static inspection can establish a declaration, a string literal or a visible code reference. It cannot establish that a feature ran for any particular user. No phone, private conversation, live account, production server or network capture was used.

The HTML edition embeds 14 optional evidence views. Press **E** on a slide with **Evidence +**. Short excerpts appear below too. Each view identifies the relevant file and the scope of its evidence. The slide illustrations are local and work offline. The links in this document are for further reading.

## Slides 1–10 · Agents, MCP and Playwright

- **1–5.** The host coordinates its model and clients. Each client maintains a connection to a server. Servers may expose tools, resources and prompts. The USB-C comparison is an analogy for compatibility. See [Anthropic’s announcement](https://www.anthropic.com/news/model-context-protocol) and [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture).
- **5–7.** The sequence uses the dated 2025-11-25 protocol description so the handshake is unambiguous. The diagram omits the full list response and most payload fields. The JSON example is an illustrative, valid request. The return path is condensed to a title. See [MCP lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) · [Tool discovery and invocation](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) · [Transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) · [JSON-RPC 2.0](https://www.jsonrpc.org/specification) · [Node.js child-process pipes](https://nodejs.org/api/child_process.html).
- **6–9.** The Microsoft tool catalogue documents `browser_navigate` and its URL argument. The title for [example.com](https://example.com/) is **Example Domain**. Tool availability and returned content can depend on the server release and settings. The catalogue search and registration page are fictional illustrations. See [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp) · [Click actionability checks](https://playwright.dev/docs/actionability) · [Accessible snapshots](https://playwright.dev/docs/aria-snapshots) · [DOM overview](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model).
- **10.** The keyboard names, prices and stock were invented to illustrate an observation changing a decision. The cheapest listed item is unavailable, so the agent still needs another candidate to supply five in-stock recommendations.

## Slides 11–18 · Compilation and application evidence

- **11–12, 16.** The arithmetic, function bodies and syntax tree are original teaching examples. Constant folding can make different source expressions produce the same result. [LLVM’s optimisation tutorial](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl04.html) and [JADX’s project documentation](https://github.com/skylot/jadx) explain optimisation and reconstruction limits.
- **13–14.** [Android build overview](https://developer.android.com/build) · [D8](https://developer.android.com/tools/d8) · [AAPT2](https://developer.android.com/tools/aapt2) · [R8 shrinking and optimisation](https://developer.android.com/build/shrink-code) · [App bundle format](https://developer.android.com/guide/app-bundle/app-bundle-format) · [Multidex](https://developer.android.com/build/multidex).
- **15.** The integer addition is illustrative. The assigned registers and instructions are independent of the three packages. [Android Runtime](https://source.android.com/docs/core/runtime) · [Dalvik bytecode](https://source.android.com/docs/core/runtime/dalvik-bytecode) · [JIT and AOT compilation](https://source.android.com/docs/core/runtime/jit-compiler).
- **16–18.** [Unity IL2CPP](https://docs.unity3d.com/6000.0/Documentation/Manual/il2cpp-introduction.html) · [Il2CppDumper](https://github.com/Perfare/Il2CppDumper) · [Ghidra](https://github.com/NationalSecurityAgency/ghidra) · [REA and its MCP integration](https://github.com/morluto/rea). The supplied collections already contain original packages and selected analytical output. The app guides identify JADX 1.5.7, Il2CppDumper 6.7.46 and Ghidra 12.1.4 where applicable. REA is the integration being explained. The seminar does not attribute preparation of these files to REA.

## Files and counting rules

The three archives were read in place from the supplied desktop collection. The filenames below identify the exact originals. File references in this guide are relative to the relevant ZIP. Each archive includes `GUIDE.md`, `build.txt`, `SHA256SUMS.txt`, manifest exports and indexes. The archives themselves are unnecessary for playback.

| Build file | Package ID | APK files | DEX files in base |
|---|---|---:|---:|
| `SubwaySurfers-3.73.0.zip` | `com.kiloo.subwaysurf` | 4 | 8 |
| `WhatsApp-2.26.46.82.zip` | `com.whatsapp` | 14 | 15 |
| `Instagram-458.0.0.58.163.zip` | `com.instagram.android` | 5 | 31 |

**Slide 14.** APK totals count the files ending in `.apk` under `original/`. DEX totals count `classes.dex` and root-level numbered `classesN.dex` entries in `original/base.apk`. This excludes embedded assets such as an additional DEX under an assets directory. A split package and an additional DEX measure different aspects of packaging.

### Slides 17, 19–24 · Subway Surfers 3.73.0

- **17.** `index/inventory.tsv` records `assets/bin/Data/Managed/Metadata/global-metadata.dat` in the base and `lib/arm64-v8a/libil2cpp.so` in the arm64 split. `unity/declarations.cs` and `unity/selected.cs` are metadata-derived declarations. `unity/native.c` contains selected approximate native pseudocode. A recovered declaration may have an empty stub.
- **19–20, 24.** In `unity/selected.cs`, count named constants belonging to `RequirementType`. Exclude `None = 0` and `Unused_001 = 40` from 160, leaving 158. The separate `UserStatKind` enumeration has 54 named constants. The declarations contain `IsAppInstalled = 44`, `HoursSinceLastAdWatch = 85`, `RunCounts`, `DeviceMemory`, `GeoRegion`, `SelectedCharacter`, `SelectedHoverboard`, `HasCurrency` and `NumSessions`. A numeric ID identifies a name. [Android package visibility](https://developer.android.com/training/package-visibility) affects which packages can be queried.
- **21.** The supplied brief pairs `HoursSinceLastAdWatch`, `GreaterEqual` and 168 hours. The threshold and ad eligibility rule remain examples. Individual names such as `RewardDoubler` and `GreaterEqual` occur in metadata and `ad_impression` occurs in base `classes5.dex`. This does not tie them to one event with Unity, `ab_list` and revenue. No live event or seven-day timer was verified.
- **22.** The seminar brief supplies `hoverboard_single`, `ab_coin_price_consumables_D` and the two example prices. No live prices or allocation rules are established here. 1,000 ÷ 300 ≈ 3.33. The relative increase is (1,000 − 300) ÷ 300 × 100 ≈ 233.33%.
- **23.** Given example speeds of 164 and 204 units per second, 100 ÷ 164 ≈ 0.609756 s and 100 ÷ 204 ≈ 0.490196 s. The difference is about 119.56 ms. The speed increase is 40 ÷ 164 ≈ 24.39%. A common time scale preserves the speed ratio in the HTML illustration. See [Unity frame timing](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Time-deltaTime.html).
- **24.** The proposed 112 variations come from the seminar brief. No experiment inventory, assignment mechanism or link between purchases and play speed was verified. [Firebase A/B Testing](https://firebase.google.com/docs/ab-testing) illustrates the engineering concept without implying that this title uses that service.

### Slides 25–30 · WhatsApp 2.26.46.82

- **25.** [WhatsApp security](https://www.whatsapp.com/security) and [Meta’s explanation of end-to-end encryption](https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/) describe personal communications. The encryption drawing illustrates the distinction between message contents and operational events. It does not map every value to a recipient.
- **26.** Excluding its header, `index/falco.tsv` has 1,007 rows and 1,007 distinct values in the fourth column. Its scope is direct constant-string returns from `getEventNameForFalco()`. Dynamically computed names are outside the population. The earlier 1,001 figure for 2.26.45.71 and proposed 17 active models come from the brief and are unverified. No like-for-like change is inferred.
- **27.** The WamCall map write is shown below. The 48 kHz, 20 ms illustration uses 48,000 × 0.020 = 960 samples per channel. It uses synthetic frames. [RFC 6716](https://www.rfc-editor.org/rfc/rfc6716) provides audio frame context only. The measurement algorithm, exact pipeline and actual sample rate are unknown for this case.
- **28.** `code/events/0937-X.Fma.java` contains both `WamRevokeMessageSend` and `revoke_duration`. A similarly named field also occurs elsewhere. `code/events/0650-X.642.java` pairs the view-once action event with `vo_ss_action`. The index links `wam_screenshot_blocked` to `code/events/0867-X.DJt.java`. None establishes a sender notification. The chat and three-second interval are fictional.
- **29.** The six contact-related strings are present as literals in `original/base.apk` → `classes11.dex`. Their presence does not put them in one scoring formula. The contact names and numbers are fictional. The request builder supplies separate evidence for the two pog counters. Their precise business meaning remains uncertain.
- **30.** In `code/com.whatsapp.wamo.request.WamoRequestManager.java` map writes include `battery_level`, `is_charging`, `connection_type`, `device_model`, `push_name`, `encrypted_yob` and `num_unseen_pogs`. Values can be conditional and belong to different maps. [Meta’s Status ads announcement](https://about.fb.com/news/2025/06/helping-you-find-more-channels-businesses-on-whatsapp/) establishes the product context. It does not verify a payload, who could decrypt a value or how a server uses it.

### Slides 31–36 · Instagram 458.0.0.58.163

- **31–32.** The scrolling feed is fictional. `index/registry.tsv` contains 735 rows after its header, with distinct IDs and distinct keys. The archive guide scopes the list to the `r3` array in `code/X.09sG.java`, excluding other dictionaries and the type array. The earlier 642 figure for 454.0.0.54.77 and the proposed 40 models are unverified brief figures. Executorch and PyTorch splits are evidence of infrastructure. They do not yield an active model count.
- **33.** Registry entries 22, 23, 26, 37, 38, 73 and 176 relate to low power, thermal state, battery percentage, dark mode, font scale, output volume and video headphone views. Charging is general device context. No matching charging key is asserted for this registry. [Android thermal guidance](https://developer.android.com/games/optimize/adpf/thermal) explains a possible engineering use.
- **34.** `IG_ADS_ODML_SCROLLING_SPEED` is a literal in base `classes2.dex`. The three reversal keys come from registry IDs 85, 139 and 198. The feed is drawn to scale within the slide. The example velocities are +3,000, +300, 0, −1,000 and 0 px/s. A replay can leave the scroll position unchanged.
- **35.** Registry entries 318 and 222 name fatigue and a surface exit after an ad. The five viewing times supplied for the fictional ad are illustrative. They reveal no production threshold.
- **36.** Registry entry 48 and `code/X.00vG.java` show an elapsed-time key and an example fallback assignment. [Android SystemClock](https://developer.android.com/reference/android/os/SystemClock) documents elapsed time that can include sleep. The exact clock used here is unknown. See [Meta’s high-level ranking description](https://about.fb.com/news/2023/06/how-ai-ranks-content-on-facebook-and-instagram/) and [Google’s recommender overview](https://developers.google.com/machine-learning/recommendation/overview/types) for general context. No model weights or ad-request contents can be derived from this list.

## Slides 37–39 · Interpretation

Requirement names, returned event literals and registry entries are different quantities. The ladder is a teaching framework for asking what a given observation supports. None of the three categorical statements on slide 38 is established by the supplied evidence. An absence of sufficient evidence leaves a question open.

## Evidence views by slide

The following short selections come from the supplied artifacts. Separate lines may come from different positions in a file. The registry views display the ID and key columns. Code reconstruction can lose details.

### 19 · Where did 158 come from?

`unity/selected.cs  /  RequirementType`

```text
public const RequirementType None = 0;
public const RequirementType Unused_001 = 40;
public const RequirementType IsAppInstalled = 44;
```

We counted 160 declarations and set aside the first two names shown here. This file gives no live experiment total.

### 20 · A rule has a name and a number

`unity/selected.cs  /  selected declarations`

```text
public const RequirementType IsAppInstalled = 44;
public const RequirementType HoursSinceLastAdWatch = 85;
public const RequirementType GeoRegion = 88;
```

44 identifies a requirement type. It tells us neither which package was checked nor whether this rule ran.

### 21 · The timer has a name

`unity/selected.cs  /  declaration`

```text
public const RequirementType HoursSinceLastAdWatch = 85;
```

85 is the identifier. The 168-hour threshold is illustrative.

### 24 · Two different kinds of names

`unity/selected.cs  /  selected declarations`

```text
public const UserStatKind TotalGames = 1;
public const UserStatKind TotalIAPs = 2;
public const UserStatKind TotalIAPCurrencySpent = 3;
public const RequirementType TotalIAPPurchased = 58;
```

A purchase statistic and a requirement can coexist without any rule that connects spending to speed.

### 26 · What did we count?

`index/falco.tsv  /  selected returned literals`

```text
wam_call
wam_view_once_screenshot_actions
wam_screenshot_blocked
wam_revoke_message_send
```

The index has 1,007 distinct strings returned directly by getEventNameForFalco(). An event can be defined and never fire.

### 27 · A counter enters a map

`code/events/0009-com.whatsapp.fieldstats.events.WamCall.java`

```text
map.put("record_non_silence_frame_count_during_mute", this.recordNonSilenceFrameCountDuringMute);
```

This is a map entry for a count. The line gives no evidence that the underlying audio was saved or sent.

### 28 · Which clock does it use?

`code/events/0937-X.Fma.java  /  selected map write`

```text
linkedHashMapA15.put("revoke_duration", this.A05);
```

The recovered code gives this field a value. We still need the origin and unit of that value to interpret the timer.

### 29 · Two counters in a request builder

`code/com.whatsapp.wamo.request.WamoRequestManager.java`

```text
linkedHashMapA07.put("num_available_pogs", String.valueOf(number.intValue()));
linkedHashMapA07.put("num_unseen_pogs", String.valueOf(number2.intValue()));
```

These are separate writes. Their names suggest available and unseen items. A contact ranking formula does not follow from them.

### 30 · Two fields, two map names

`code/com.whatsapp.wamo.request.WamoRequestManager.java  /  selected lines`

```text
linkedHashMapA0B.put("encrypted_yob", strA01);
linkedHashMapA07.put("push_name", strA0G);
```

Notice A0B and A07. These lines alone cannot show that both values ended up in the same network message.

### 32 · The first and last entries

`index/registry.tsv  /  ID and key`

```text
1    qs_request_id
2    ranking_session_day_of_week
734    seen_states
735    app_session_fg_visit_start_regime
```

All 735 IDs and all 735 key names in this array are distinct. Other dictionaries sit outside this count.

### 33 · A thermal reading has a key

`code/X.00vG.java  /  selected line`

```text
map.put("ranking_session_thermal_state", Integer.valueOf(i2));
```

Registry entry 23 has a corresponding map write. This gives no answer about how a model weights the value.

### 34 · One gesture, three scopes

`index/registry.tsv  /  ID and key`

```text
85    app_session_scroll_reversal_count
139    fg_session_scroll_reversal_count
198    ranking_session_scroll_reversal_count
```

The prefixes distinguish app, foreground and ranking sessions. The registry alone cannot tell us how those sessions reset.

### 35 · Two separate counters

`index/registry.tsv  /  ID and key`

```text
318    fg_session_ad_repetition_fatigue_count
222    ranking_session_unengaged_surface_exit_after_ad_count
```

A fatigue count and an exit count have different names. Neither entry tells us the number of seconds that triggers it.

### 36 · What if a value is missing?

`code/X.00vG.java  /  selected line`

```text
map.put("ranking_session_time_since_last_any_engagement_incl_sleep", -1L);
```

The surrounding code checks whether the map is missing this key. Here it writes −1. That may mark a missing value.

## Artwork and presentation files

The existing local HTML and PowerPoint provide the cream paper theme, colour palette, sticker artwork, navigation, slide proportions, presenter interface and app icons. The HTML embeds Archivo Black, Space Grotesk and Jet and retains the original licence notices. The PowerPoint uses the matching original PowerPoint text treatment with editable titles, diagram states, tables and charts. It contains its own embedded chart data.

- [HTML PPT](https://github.com/lewislulu/html-ppt-skill) supplies the base runtime under the MIT licence. Seminar controls and diagrams were adapted locally.
- [OpenMoji](https://openmoji.org/) by the OpenMoji project, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The illustrations include the [skateboard symbol](https://github.com/hfg-gmuend/openmoji/blob/master/color/svg/1F6F9.svg) used as a stand-in for the example virtual item. Scaled and rotated illustrations retain that licence.
- App icons came from the existing local deck. Publisher listings identify [Subway Surfers](https://play.google.com/store/apps/details?id=com.kiloo.subwaysurf), [WhatsApp](https://play.google.com/store/apps/details?id=com.whatsapp) and [Instagram](https://play.google.com/store/apps/details?id=com.instagram.android). The listings do not establish the behaviour of the sampled builds.

## Archive fingerprints

SHA-256 of the complete local ZIP files, to distinguish the exact evidence sets from other versions.

- `Instagram-458.0.0.58.163.zip`  
  `367607b81fe921b7064714370e3dd19cefe38546360c4901ca201983dca7aa75`

- `SubwaySurfers-3.73.0.zip`  
  `5b89c80de441097b188f4503d58c8a463da1bb803c928245fd887767076cadb6`

- `WhatsApp-2.26.46.82.zip`  
  `683677ec7220f4f08815046bdeeaadbf72ce94134fe0bdcd527b2176f227fac0`
