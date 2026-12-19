# Arca Live personal Morphe patches

This repository contains experimental [Morphe](https://github.com/MorpheApp/morphe-patcher) patches for **Arca Live Plus** (`live.arca.android`). It contains patch source only, not the vendor APK, decompiled application, signing keys, or account data. It is not affiliated with Arca Live or Morphe.

## Patches

- **Morphe 설정·광고·스프링 전환:** Adds a separate **설정 → Morphe 설정** page with runtime controls for app-owned ads and article-view reuse. The ad switch controls the app-owned `/api/v1/pagead` request and its `¡Hola!` slot. The separate user text-ad API, posts, comments and linked images remain available. User-created advertisements in posts are untouched. When the ad switch is off, the original ad slot returns. App-owned ad requests read a cached switch rather than preferences from disk each time. Article-view reuse reduces repeated body setup and is described in the [article rendering notes](docs/article-rendering.md). The four shared Compose navigation transitions retain the vendor's left/right directions and travel distances; their 250 ms tween is replaced by a critically damped spring (damping ratio 1.0, stiffness 600, 1-pixel IntOffset visibility threshold). Pure slides read their animated position in the existing graphics layer rather than the measurement pass, avoiding measurement invalidations caused by that position. Transitions with size or alignment animation retain the original path. There are no animation controls, extra frame loops, forced refresh rates, or changes to Activity animation resources. See [rendering and maintenance notes](docs/rendering.md).
- **분석 수집·백그라운드 작업 축소:** Sets Firebase Analytics, Crashlytics and Sessions collection flags to false, disables analytics-only measurement and session services/jobs, and removes advertising-ID and install-referrer permissions. Firebase Messaging and Remote Config remain for notifications and app settings. This avoids those background entry points but does not establish that every possible telemetry request is gone or quantify battery savings.
## 0.3.27 download behavior rollback

Removes the custom Plus media-save patch in full. Image, GIF and video saving now use the original app implementation, including its original request, progress, queue, cancellation and MediaStore write behavior. The two remaining patches are the Morphe settings/ad/navigation patch and analytics/background collection reduction. The source bundle and emulator app-launch check pass. Download completion could not be runtime-verified in this environment because `ac-o.arca.live:443` refused the connection from both the emulator and host; restoring the original code path does not establish that the remote server is reachable.

## 0.3.28 Android bundle correction

Rebuilds the 0.3.27 source as a Morphe Android bundle with DEX entries. The earlier 0.3.27 release was built as a desktop/JVM bundle without DEX, so Android Morphe could not load its patch list. This release keeps the same patch behavior and fixes the bundle format.

## 0.3.26 download-client rollback

Removes the 0.3.23 static HTTP-client reuse hook after a report that enabling the media patch prevented channel entry. Streaming MediaStore writes, bounded output buffering, progress handling and download-queue recovery remain. The client-reuse hook only targeted the app's media service, but its runtime interaction was not independently isolated. APK patch application is not proof that channel navigation works; verify channel entry on-device before treating this as confirmed.

The verified baseline is **Plus 0.9.32768** (`versionCode 122768`, original APK SHA-256 `0EBA2DCB598B9F3AB6720266DF1E4E822D3A9522AED43479F79AE3C8BA2E0AB4`, publisher signing certificate SHA-1 `D7F68DAD9E0C02DCF5A4167BE13E86B5E68696B5`). Later versions are marked experimental and each required class/method anchor is checked at patch time. Review and test every app update before use.

## Build and install

The [Morphe Gradle setup](https://github.com/MorpheApp/morphe-patcher/blob/main/docs/2_1_setup.md) requires JDK 21, Android SDK and GitHub Packages authentication with `read:packages`.

```sh
./gradlew :patches:buildAndroid generatePatchesList
```

The resulting bundle is `patches/build/libs/patches-0.3.16.mpp`. In Morphe Manager, add `https://github.com/Lumi-01/arca-personal-patches` as a [patch source](https://github.com/MorpheApp/morphe-manager/blob/main/docs/patch-sources.md) and patch your own copy of the app. The experimental [v0.3.16 release](https://github.com/Lumi-01/arca-personal-patches/releases/tag/v0.3.16) supplies the bundle directly. Morphe's signature differs from the publisher's, so installing over the stock app may require backing up local data and uninstalling it first. Keep the same Morphe signing key for future patched updates.

## 0.3.16 body and comment placement

The remaining report concerns article images/content covering comments. The body now uses a normal LazyColumn item with zero additional translation. A Compose pin retains its composition while scrolling away, and is released when that composition ends. **본문·댓글 겹침 방지** controls the change after an app restart. Version-number filtering is removed for all three patches. Build and original-APK patch application pass. Runtime overlap resolution, scrolling/media behavior and battery impact remain unverified because reproduction testing is stopped at the user's request. [Implementation and verification scope](docs/body-position.md).

## 0.3.15 body-position candidate

The user still reports overlap after 0.3.14. **빠른 스크롤 시 본문 위치 보정** reads the sticky article body's list index, scroll offset and measured height from the consumer's current Compose snapshot, instead of collecting a combination of three asynchronous snapshot flows. The original position formula, WebView, comment layout and media handling remain. This switch defaults on and takes effect after restarting the app. The original collector is used when it is off. The unused WhileSubscribed flow is not collected when enabled; its construction is retained for bytecode compatibility. No timer or extra polling loop is added.

The unconditional intrinsic-text-height recalculation added in 0.3.14 is rolled back to font/direction-based invalidation, since it did not resolve the report. The font-scale cache check remains. This is a candidate correction, not a confirmed fix: runtime reproduction tests remain stopped at the user's request. Build and APK patch-application checks do not establish runtime behavior or battery savings. See [analysis and verification limits](docs/body-position.md).

When publishing a new `patches-bundle.json`, keep `created_at` in Morphe's local date-time format (`YYYY-MM-DDTHH:mm:ss`, without `Z` or an offset). Morphe Manager 1.34.0 cannot parse a UTC suffix in this field and then reports that the bundle could not be downloaded.

Generate metadata with `python scripts/bundle-metadata.py --release v<VERSION>` after uploading the bundle. Publish the metadata to both `main` and `dev`: Morphe's prerelease toggle reads `dev`, not the GitHub release's prerelease flag. Both branches currently supply the same experimental bundle. After pushing, run `python scripts/bundle-metadata.py --remote` to verify both canonical source URLs, the public download, its SHA-256, and the internal bundle version. Shell locale date conversions are not supported.

## Verification and limits

## 0.3.18 download progress and queue recovery

Unknown-length (chunked) responses previously used `max(contentLength, 1)` as the progress denominator. For these responses the UI percentage could exceed the integer range on large media, producing invalid or misleading progress. Active progress is now capped at 99%; the completed state replaces it after the body is saved. Also, the download coroutine's error branch recorded `FAILED` and cleared the active item but omitted the same list refresh and queue signal used on success. A network or MediaStore error could therefore leave the visible item spinning and prevent later queued downloads from starting. The failure branch now publishes the failed item and advances the queue. The error itself remains a failure, with the existing retry action available. This source change has not yet been runtime-verified on a device.

## 0.3.19 unknown-length progress overhead

The prior progress wrapper still posted a main-thread callback for every network read when a response had no `Content-Length`, even though its percentage was meaningless. Unknown-length responses now skip intermediate percentage calculations and keep the app's indeterminate download indicator until EOF. Known-length progress is unchanged. This is intended to reduce UI-thread message churn; it does not increase server throughput, retry a failed request, or establish a measured speed gain. Network failures still need their error and URL to identify a server-side cause.

## 0.3.20 cancellation state

Per-item and clear-queue cancellation now records the cancelled UUID. If the network read reports an I/O error instead of `CancellationException` while cancellation is in flight, the queue consumes that marker and skips adding a failed item. Starting a new attempt clears stale markers. This prevents the occasional failure notice after a user-cancelled download; transfer speed is unchanged.

## 0.3.21 cancellation rollback

The 0.3.20 cancellation hook is withdrawn after the user reported that the patched app would not start. The download cancellation bytecode is restored to the previous implementation; streaming saves, progress handling and failure queue recovery remain. Runtime cause is unconfirmed because no device was connected for log capture.

Version 0.3.8 is withdrawn after a user reported that the patched app no longer starts. Version 0.3.9 completely removes its Compose text-cache bytecode patch, added fields and settings switch, restoring the v0.3.7 application patch and extension source. Publication metadata validation and both main/dev source branches are retained. This rollback does not fix or confirm the cause of the original comment-overlap report; the precise startup exception has not been captured. Device runtime testing remains skipped at the user's request. Build/application/signing results and the previous v0.3.7 runtime tests are separate evidence, not a claim that v0.3.9 was launched on the user's phone. The withdrawn implementation is documented for maintenance in [text layout notes](docs/text-layout.md).

Version 0.3.7 removes duplicate DOM-to-HTML serialization: the original final selection serialized the same body twice and eagerly built an unused expand-images button; it now serializes once and builds the original button only when selected. This safe calculation reduction is always applied. With **본문 표시 최적화** on, empty content without votes bypasses DOM preparation, while nonempty HTML is prepared by one finite background worker owned by the original Compose remember group. Work is cancelled when that group is forgotten or abandoned, queued cancelled tasks are removed, and the worker retires after 10 seconds idle. No network prefetch, polling or extra frame loop is added. Native body-view construction follows the original first-resume signal; a body already shown remains present during exit motion. The option restores synchronous preparation and original view-construction timing for subsequent articles when off. The duplicated serialization fix retains the original theme, image-folding, iframe and vote paths; local diagnostic builds produced matching output lengths and hashes for 20 fixed-input cases covering both themes and data-saver states. The diagnostics are excluded from the published bundle. See [CPU measurements and limits](docs/article-rendering.md). A separate short emulator test measured app-and-renderer CPU usage during repeated article navigation at 10.37% for unchanged stock logic, 8.76% for v0.3.6 and 8.82% for v0.3.7 (four-core capacity = 100%). This is about 15% below stock, but shows no additional reduction versus v0.3.6; idle results were similar. See [CPU comparison and method](docs/cpu-comparison.md). Emulator frame results remain variable, and phone smoothness and battery savings remain unmeasured.

Version 0.3.6 adds **본문 표시 최적화** in Morphe settings. It keeps at most one paused, empty article WebView for reuse in the same foreground Activity and exact Context, binds fresh callbacks for the new article, and releases the cached view on Activity pause/destruction, configuration change or memory pressure. Cookies and shared HTTP caches are preserved; no article is prefetched and no hidden WebView is created at startup. HTML loading follows the app's existing resumed-state signal, separating page rendering from navigation while the entry is paused. Turning the option off restores fresh-view creation and the original HTML loading timing. It has a small bounded memory cost, and the first provider initialization still occurs normally. See [article rendering, measurements and maintenance](docs/article-rendering.md). In a short 120 Hz emulator comparison, repeated factory setup fell from 9.6–15.3 ms to 0.6–1.4 ms and the worst frame per entry from 49–58 ms to 34–42 ms. These are three warm entries per mode, not a phone benchmark or a guarantee of smoothness. Phone smoothness and battery savings remain unmeasured.

Morphe Desktop 1.18.1 applied the three default patches to the Plus baseline. On an Android 15 x86_64 emulator, Plus opened a channel and post, kept the text-ad row, removed the `¡Hola!` area without a blank gap, and saved a 123 KB image into `Pictures/ArcaLive`. The Morphe settings page opened without clipping and shows no animation controls. A screen recording with Android's animator duration scale set to 1.0 shows the patched app sliding in the original left/right directions on both channel and post navigation. Earlier emulator recordings appeared to show no animation because that AVD's animator duration scale was 0. The user reported the missing animation and stutter on a real phone; that phone's animation settings and the spring's appearance there have not been verified. Article content can still have a short blank/loading period before network data arrives. Login, posting, push delivery, other Android releases, batch download speed and real-device battery impact have not been verified. The source could still change between app releases, and this patch does not guarantee a speed increase or a measurable battery improvement.

The user reported worse stutter with v0.3.4 on a 120 Hz phone. That version shortened the motion with stiffness 1200; its lower frame count on a 60 Hz emulator did not establish a reduction in work per frame. Version 0.3.5 restores stiffness 600 and defers slide-state reads to the graphics layer. The test AVD was cold-booted with `hw.lcd.vsync=120` and host GPU rendering; Android reported a 120 Hz active render rate and 8,333,333 ns frame intervals. A recording and UI checks confirm settings/download navigation, the original slide geometry, channel/post loading and back navigation. Physical-phone smoothness and battery savings remain unmeasured.

The Java-only injected extension previously bundled unused Kotlin runtime and annotation classes. Excluding them reduced its DEX from about 2.28 MB / 1,128 classes to a small Java-only DEX. This is a size and class-loading reduction, not proof of a frame-rate gain. On a connected Android 17 phone running Plus 0.9.32768, Android reported the installed app's dex optimization as `verify`. After `adb shell cmd package compile -m speed -f live.arca.android` and an app restart, observed janky frames fell from 125/944 (13.2%) to 42/1041 (4.0%) in user-driven channel/post navigation, with a small subjective improvement. The runs were not identical, so this is diagnostic evidence rather than a guaranteed result. The command is optional, requires ADB access, and Android may reset compilation after an app update. The original app already bundles AndroidX ProfileInstaller and a baseline profile; a patched Plus build logged `RESULT_INSTALL_SUCCESS` on an Android 15 emulator, so `verify` alone does not show that its profile installer failed.

The patches target app-owned requests. Embedded web content or user-provided links may still make their own network requests.

## 0.3.10 text-height candidate fix

Adds restart-applied **댓글·본문 글자 높이 보정** under Morphe settings. Cached intrinsic heights are checked against font staleness and layout direction; completed text layouts record the exact intrinsics used, so a refreshed font cannot silently reuse a paragraph from the previous font. Existing layout objects remain available until remeasurement. This does not add fixed row heights, clipping or a frame polling loop. The prior 0.3.8 branch-label bug was reproduced as a startup ANR; inserted branches now use label-aware insertion.

Android 15 emulator: signed patched app installed and launched; channel/article and mixed text/image comments loaded; 20 rapid swipes were checked at normal font scale and another 20 at 1.4× scale with no crash or visible overlap in the inspected viewport. The user's intermittent device-specific symptom was not independently reproduced before the fix, so this remains a candidate, not a confirmed cure for every overlap. No CPU/battery gain is claimed. See [text layout notes](docs/text-layout.md).

Version 0.3.11 adds cooperative cancellation checkpoints to the background article formatter. When a discarded article has already cancelled its FutureTask, media-loop and serialization checkpoints stop work whose result cannot be shown. Active article output, synchronous formatting, downloads and media playback are unchanged. Cancellation cannot interrupt the HTML parser midway; it takes effect at the next checkpoint. The existing body-optimization switch controls the worker path. The 0.3.10 text-height candidate remains included. No new whole-app CPU or battery percentage has been measured.

## 0.3.12 CPU-change rollback

At the user's request, the 0.3.11 cooperative formatter-cancellation hooks, BodyWork helper and its worker registration are removed. App patch/extension source returns to the 0.3.10 baseline; advertising removal, streaming saves, existing body-view reuse and the text-height candidate fix remain. The 0.3.11 CPU comparison did not demonstrate an overall reduction. Image-download improvements are being investigated separately and are not included in this rollback release.

Version 0.3.13 improves media output buffering only. The 0.3.11 formatter cancellation hooks remain removed, as in 0.3.12. Run `python scripts/check-stream-copy.py` to check short reads, final flush, exact bytes and stream cleanup on read/write failure. No connection, DNS, retry, progress callback or download-queue behavior is changed.

## 0.3.17 오류 처리 보완

떠난 글의 취소된 본문 변환은 미디어 반복 처리와 직렬화 경계에서 종료합니다. 기존 작업자 하나와 취소 요청을 사용합니다. 이전에 되돌린 0.3.11의 협력적 취소 부분을 이번 오류 수정 요청에 따라 다시 도입했습니다. 파싱 자체를 즉시 중단하지는 못하며 전체 CPU·배터리 절감은 미측정입니다.

