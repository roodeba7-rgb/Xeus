XEUS Music Player
​<p align="center">
<strong>A modern, offline-first Android music player built with Kotlin, Jetpack Compose, and AndroidX Media3—featuring a translucent Liquid Glass UI and comprehensive audio utilities inspired by Lark Player.</strong>
</p>
​✨ Overview
​XEUS combines high-performance background audio playback with a tactile Liquid Glass UI—layered frosted surfaces, specular highlights, radial depth gradients, and a floating glass Now Playing dock. Designed for local music libraries, XEUS gives listeners full control over their sound without requiring an internet connection.
​🎧 Key Features
​🎨 Liquid Glass Interface
​Frosted Translucent Surfaces: Custom liquidGlass Compose modifier with multi-stop glass gradients and crisp 1.dp specular borders.
​Floating Now Playing Dock: Persistent glass control pill with quick play/pause, track skipping, and interactive scrubbing.
​Ambient Radial Backdrop: Deep obsidian canvas illuminated by subtle cyan, violet, and rose light refraction.
​🎵 Library & Playback
​Automatic Local Audio Scanning: Scans device storage via Android MediaStore with runtime permission support for Android 13+ (READ_MEDIA_AUDIO) and legacy Android versions (READ_EXTERNAL_STORAGE).
​Smart Organization & Search: Instant search across song titles, artists, and albums, plus quick category filtering (All, Favorites, Albums, Folders).
​Background Playback Service: Powered by AndroidX Media3 (ExoPlayer + MediaSessionService) for uninterrupted background audio, lock-screen controls, and headset/noisy-audio handling.
​🎛️ Audio Studio & Listening Tools
​Multi-Band Equalizer & FX: 5-band frequency slider controls (60Hz, 230Hz, 910Hz, 3.6kHz, 14kHz), preset switching, and playback speed adjustments.
​Synchronized Lyrics View: Dedicated glass lyrics tab for following along with your tracks.
​Sleep Timer: One-tap cycling sleep timer (15m → 30m → 60m → Off) right from the top bar.
​🛠️ Tech Stack
