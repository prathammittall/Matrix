# MATRIX — AI Dead-Reckoning Navigation

MATRIX keeps a vehicle's position updating through GNSS outages (tunnels, urban
canyons, jamming) by reading the phone's IMU (accelerometer + gyroscope) and
predicting velocity and heading with a trained neural model, fused through a
complementary filter into a dead-reckoned track. When GNSS returns, the app
snaps back to it.

The system has three parts:

| Part | What it is | Status |
|---|---|---|
| [`model/`](model/RUN.md) | Training pipeline, frozen checkpoints, complementary filter | **Frozen — read-only** |
| [`backend/`](backend/README.md) | FastAPI service that serves the frozen model over HTTP | Active |
| [`mobile/`](mobile/README.md) | Expo / React Native app — runs the frozen model on-device via ONNX Runtime | Active |

For day-to-day running of the app, see **[FRONTEND_RUN.md](FRONTEND_RUN.md)** —
the full operating manual. For session continuity / project history, see
**[HANDOFF.md](HANDOFF.md)**.

---

## How it works

1. **Input contract**: 50 samples × 6 channels @ exactly 10 Hz, channel order
   `acc_x, acc_y, acc_z, gyro_x, gyro_y, gyro_z` (acceleration in m/s², gravity
   retained).
2. **Two frozen models**:
   - **Δv model** (`model/experiments/delta_v/checkpoints/best_k5_huber.pt`) —
     predicts short-horizon velocity change (k=5) plus yaw rate.
   - **Absolute-v model** (`model/baseline/checkpoints/best_huber.pt`) —
     low-frequency velocity anchor.
3. **Complementary filter** (τ=20 s, k=5, dt=0.1, velocity floor 0, no learned
   weights) fuses the two velocity estimates and dead-reckons heading +
   position from them.
4. **Two ways to run the same frozen pipeline**:
   - **On-device (default)**: both models exported to ONNX, bundled into the
     app, executed on-phone with `onnxruntime-react-native`; the filter is
     ported to TypeScript and pinned to the Python original by golden-vector
     tests. Works fully offline (basemap tiles excepted).
   - **Backend (optional)**: the same frozen PyTorch models served over HTTP
     by FastAPI — useful for debugging, parity-checking the on-device path, or
     running in a server context.
5. **State model**: `GnssState` (receiver), `InferenceState` (ML), and
   `NavigationMode` (what the app currently navigates by) are tracked
   separately. Rule: `GNSS outage + inference down → DEGRADED` — the app shows
   no position rather than a guess.

---

## Project structure

```
Pre ppt round prototype/
├── model/                 FROZEN ML system — training pipeline, checkpoints,
│                          preprocessing (pass1–pass12), complementary filter.
│                          NEVER MODIFY. See model/RUN.md.
├── backend/               FastAPI inference service + export/validation tools.
│                          Imports model/ read-only. See backend/README.md.
├── mobile/                Expo / React Native app (9 screens: Dashboard, Live
│                          Navigation, History, Settings, Demo Mode, Diagnostics,
│                          Session detail, Outage analytics, About).
│                          MapLibre + OpenStreetMap tiles (no API key/billing).
├── reports/               Frozen experiment write-ups (baseline training,
│                          Δv, complementary fusion, feature ablation).
├── requirements.txt       Pinned Python deps for the frozen ML stack.
├── FRONTEND_RUN.md        Full operating manual for backend + mobile app.
└── HANDOFF.md             Session handoff notes / project history.
```

---

## Quick start

Four terminals, run from the project root unless noted. Full detail,
prerequisites and troubleshooting live in **[FRONTEND_RUN.md](FRONTEND_RUN.md)**.

### 1. Python environment (model + backend)

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Verify the frozen model hasn't changed

```powershell
python backend/tools/verify_ml_integrity.py
```

Expect: `UNCHANGED - every frozen artifact is byte-identical to the baseline.`

### 3. Backend (optional — the app runs the model on-device by default)

```powershell
python -m uvicorn matrix_service.api:app --app-dir backend --host 0.0.0.0 --port 8000
```

Interactive docs at <http://127.0.0.1:8000/docs>.

### 4. Mobile app

```powershell
cd mobile
npm install
npx expo start --dev-client     # Metro bundler
npx expo run:android            # builds + installs a dev client (once)
```

Release APK:

```powershell
cd mobile
./scripts/build-apk.ps1
```

> **Expo Go will not work** — the app uses native modules (MapLibre, ONNX
> Runtime) not bundled in Expo Go SDK 53+. Use a development build.

---

## The absolute rule: `model/` is frozen

Nothing under `model/` — weights, architecture, preprocessing, scaler, feature
order, Δv formulation, yaw target, τ, dead-reckoning maths, dataset, or splits
— is ever modified by the backend or mobile app. They import from it read-only.
Re-verify at any time with `python backend/tools/verify_ml_integrity.py`
(hashes 638 files against `backend/ml_integrity_manifest.json`).

---

## Tech stack

- **Model**: PyTorch, trained on the IO-VNBD smartphone IMU dataset.
- **Backend**: FastAPI, Python 3.13, ONNX export tooling.
- **Mobile**: Expo SDK 57, React Native 0.86, TypeScript, MapLibre +
  OpenStreetMap, `onnxruntime-react-native` for on-device inference.
- **Testing**: pytest (backend, 28 tests), Jest (frontend, 153 tests),
  golden-vector parity tests pinning the TypeScript filter port to the
  Python original.

---

## Documentation map

| Document | Covers |
|---|---|
| [model/RUN.md](model/RUN.md) | Training pipeline, dataset, frozen checkpoints, filter freeze procedure |
| [backend/README.md](backend/README.md) | Inference API, ONNX export, yaw-sign validation, streaming parity |
| [mobile/README.md](mobile/README.md) | App screens, services layer, build/run instructions |
| [FRONTEND_RUN.md](FRONTEND_RUN.md) | End-to-end operating manual (install → run → build APK) |
| [HANDOFF.md](HANDOFF.md) | Session-by-session project history and current state |
| [reports/](reports) | Experiment write-ups: baseline training, Δv, complementary fusion, feature ablation |
