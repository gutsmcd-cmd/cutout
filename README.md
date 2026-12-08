# きりぬき / Cutout

**Offline AI: 44 MB one-time download / オフラインAI：初回のみ 44 MB ダウンロード**

写真の背景を消して、組み合わせる。Remove backgrounds and build new pictures.

- On-device background removal (BRIA RMBG-1.4, 8-bit quantized ONNX, 44 MB, via transformers.js / onnxruntime-web on WASM; the runtime is bundled, nothing is loaded from a CDN). Downloaded once from this site, checked, then works offline. Your photos never leave the device.
- Keep/erase refine brush and edge softening.
- Layer editor: cutouts, photos, text (incl. Zen Maru Gothic), drawing, shapes, solid/gradient/photo/blurred backgrounds; move, pinch-zoom/rotate, handles, snap to centre, shadow, outline, opacity, lock, hide, reorder, duplicate, undo/redo.
- Projects saved locally (IndexedDB). Export PNG (transparent) or JPG, share or save.
- Free, no ads, no login, no analytics.

Model licence: RMBG-1.4 is released by BRIA AI under a non-commercial licence; this app is free and non-commercial.
App code: MIT.

## Offline AI download / オフラインAIのダウンロード

Tap **Download offline AI** once (Wi-Fi recommended). The model files come from this same site, in small parts that are each checked (SHA-256). If the connection drops it retries by itself and continues where it left off, even after closing the app. When the card says **Ready**, the AI works with no internet, in the browser, the installed app (PWA) and the Android app alike.

「オフラインAIをダウンロード」を一度押すだけ（Wi-Fi推奨）。モデルはこのサイトから小分けで届き、1つずつ検査（SHA-256）します。途中で切れても自動で再試行し、アプリを閉じても続きから再開。「準備完了」と出たら、ブラウザ・ホーム画面アプリ・Androidアプリのどれでもネットなしで使えます。
