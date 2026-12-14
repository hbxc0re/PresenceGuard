# PresenceGuard

<img width="933" height="930" alt="Screen Shot 2026-12-13 at 11 45 44 PM" src="https://github.com/user-attachments/assets/2d55fd63-1f05-4768-8327-91d30bdf64c5" />


A lightweight native macOS menu-bar and windowed presence app built with SwiftUI, `AVFoundation`, Apple `Vision`, `CryptoKit`, and `LocalAuthentication`.

## Features

- **Menu-Bar + Control Center Window:** Opens as a standard window for enrollment, live telemetry, and settings; closing the window hides the Dock icon (configurable) and keeps presence monitoring running in the macOS menu bar.
- **Face-First + Upper-Body Verification:**
  1. Detects your face (`VNDetectFaceLandmarksRequest` + `VNGenerateImageFeaturePrintRequest` on the aligned face crop) and matches facial landmark geometry + visual embeddings against your enrolled profile.
  2. Runs upper-body pose detection (`VNDetectHumanBodyPoseRequest`) to measure your **shoulder-to-shoulder span** and **shoulder-to-face-width ratio** (with optional cm calibration).
- **Toggleable Lock & Unlock Modes (in Settings or Menu Bar):**
  - **Privacy Shield + Delayed OS Lock:** Covers all connected monitors with a full-screen privacy shield when you step away, **auto-unlocks** the shield when your enrolled face and shoulders return, and optionally escalates to a true macOS lock if you stay away past the delayed timeout. Includes an emergency **Unlock with Touch ID / Password** button.
  - **True OS Lock + Auto-Wake:** Immediately locks macOS (`SACLockScreenImmediate` / display sleep fallback) when you leave and wakes the display when you return so Touch ID or password is ready. *(macOS does not permit third-party apps to bypass `loginwindow` authentication via webcam.)*
- **Encrypted Biometric Vault & Security:**
  - 100% on-device processing with zero raw webcam frames written to disk.
  - Enrolled biometric templates and app settings are encrypted at rest with **AES-256-GCM** (`CryptoKit`) in `~/Library/Application Support/PresenceGuard/` (`0700` directory, `0600` files) using a non-syncable 256-bit key stored in the **macOS Keychain**.
  - Optional **Touch ID / macOS Password** gate before accessing Settings or Re-Enrollment.
