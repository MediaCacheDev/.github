# MediaCache

Open-source media libraries for apps and the web: caching, streaming and transparent video, on Android, iOS, React Native, Flutter and every modern browser.

[mediacache.dev](https://mediacache.dev)

These libraries are built and maintained by one developer. If they save you time, you can support the work on [Ko-fi](https://ko-fi.com/oftheoverengineer).

## Media caching

[**media-cache**](https://github.com/MediaCacheDev/media-cache) is a universal media cache for every platform and framework, built for video first. It streams while caching, caches partial byte ranges, prefetches the first seconds of a video and handles HLS and DASH, on the web and through AVPlayer and ExoPlayer on mobile. It caches anything else too: images, API responses, any file. A JavaScript core serves the web frameworks, a C++17 core serves native apps, and React Native, Capacitor and Flutter sit on top of both.

| Project | |
|---|---|
| [**media-cache**](https://github.com/MediaCacheDev/media-cache) | The cache, for React, Vue, Angular, Svelte, Solid, Preact, React Native, Capacitor, Flutter, Swift, Kotlin and C++. On npm, pub.dev, Maven Central, SwiftPM and CocoaPods. |
| [**media_cache_video_player**](https://github.com/MediaCacheDev/media_cache_video_player) | Flutter's `video_player`, playing through media-cache: apps keep its controller API and widgets, and videos stream from the cache. |
| [**range-source**](https://github.com/MediaCacheDev/range-source) | Reads files by offset through HTTP range requests or your own data source, and keeps what was read on disk, in OPFS, IndexedDB or memory under one size cap. |

## Transparent video

Transparent video is one of Android's longest-standing feature requests. Developers first asked ExoPlayer for it in [August 2020](https://github.com/google/ExoPlayer/issues/7789), and the request is still open in [androidx/media#1388](https://github.com/androidx/media/issues/1388). Six years on, neither Android's video decoders nor ExoPlayer can play a video's alpha channel. Google's latest update says the decoder changes aren't on the roadmap for the next release, with only groundwork for two-track video planned in Media3. Apps make do with WebViews, chroma keys or side-by-side masks. iOS has played transparent HEVC since 2019, and on the web Safari drops WebM's alpha.

**alpha-video and alpha-video-gpu solve it on every platform:** Android, iOS, React Native and every modern browser, including the ones that can't show transparent video themselves.

| Project | |
|---|---|
| [**alpha-video**](https://github.com/MediaCacheDev/alpha-video) | Transparent video player for Android, iOS, React Native and the web. VP8, VP9 and AV1 WebM with alpha, single- or dual-stream, with hardware decoding where available. |
| [**alpha-video-gpu**](https://github.com/MediaCacheDev/alpha-video-gpu) | Transparent animations from ASTC texture arrays in KTX2 files. The GPU draws frames as stored, so dozens play at once with little CPU, in exchange for larger files. |
| [**alpha-video-gpu-encoder**](https://github.com/MediaCacheDev/alpha-video-gpu-encoder) | The CLI that makes alpha-video-gpu's KTX2 files from PNG sequences or videos. |
| [**react-native-apng-avif**](https://github.com/MediaCacheDev/react-native-apng-avif) | Animated APNG and AVIF with full alpha for React Native on Android, iOS and the web. |
| **alpha-glow-button** | A button whose hover and press glow is one pre-rendered transparent animation, played by any of the above. |
| [**alpha-video-test**](https://github.com/MediaCacheDev/alpha-video-test) | A React Native app that plays the same transparent video in every format side by side, with live FPS, CPU and memory readouts. |

alpha-video gives the smallest files. alpha-video-gpu is for screens with many animations at once. APNG and AVIF suit short loops that need no player.

### Earlier work

- [**alpha-video-ffmpegkit**](https://github.com/MediaCacheDev/alpha-video-ffmpegkit): the first attempt at transparent WebM on React Native, on FFmpegKit. Kept as a reference; new apps should use alpha-video.
- [**ffmpegkit-vp9**](https://github.com/MediaCacheDev/ffmpegkit-vp9): a minimal FFmpegKit 6.0 build for Android and iOS that decodes VP9 WebM with alpha through libvpx.
