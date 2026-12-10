# OpenMenuBar website mirror

Public website assets and 4K/90fps product film only. GitHub Pages mirror at https://funning0423.github.io/openmenubar-site/

The native app source and account backend are not included. Account links use the existing original service.

The 4K encode uses a one-second closed GOP with one reference frame and no B-frames to prevent hardware-decoder corruption during playback and seeking. Frame timing, motion, and audio are unchanged.

Both progressive encodes come from the 4K90 master and support faststart and native byte-range requests. The player selects 4K90 when its rendered width exceeds 1920 physical pixels. Smaller players, data-saving connections and slow connections default to 1080p60. The quality selector preserves the current time when switching between the two. Playback starts synchronously from the user gesture, without fetching the entire file into a Blob. The player tries a second URL for the same encode after 10 seconds of stalled startup or 25 seconds during a seek. Both media URLs support byte ranges. On Pages the fallback points to the exact media commit in this repository. Update that revision when replacing the videos. If both 4K URLs fail, playback falls back to 1080p60. No third-party telemetry is sent. Optional video-audit=1 exposes bounded local playback diagnostics; ordinary visits do not load that script.

---

## ⚖️ 许可、不可商用与免责声明 · License, Non-Commercial Use & Disclaimer

- **非商用许可 · Non-Commercial License**：本仓库中由作者（`Funning0423`）编写的网页代码与产品宣传片素材采用 [Non-Commercial License](./LICENSE)，**仅限个人浏览、学习与非商业参考**。未经作者书面授权，禁止将本仓库作者内容用于商业复制、收费分发或商业宣传。
- **第三方归属声明 · Third-Party Attributions**：
  - `assets/home-morphicons.js` 采用 MIT License（Copyright (c) 2026 Guillermo），原许可头已完整保留。
  - 页面中展示的公开影像（如 NASA 公开图片）以及第三方平台名称、图标与外链（如 Claude、GitHub、YouTube、ChatGPT 等）均归各自权利人所有。
- **免责声明 · Disclaimer**：本仓库仅作为静态展示与媒体镜像站按 **“现状（AS IS）”** 提供，不包含原生应用源码及后端账号服务；作者不对任何第三方外链或外部服务的可用性与安全性承担责任。
