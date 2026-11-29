# Remote Phantom — firmware

Compiled firmware images of **Remote Phantom**, a web remote for Devialet Phantom speakers
running on an ESP32-C3 / ESP32-C6. The boards fetch them from here when you tap
**⚙ → Appareil → Rechercher une mise à jour**.

- `manifest-<chip>.json`: latest version for that chip (version, URL, size, SHA-256, notes,
  ECDSA P-256 signature).
- `firmware/`: the images.

Each board checks the signature with the public key built into its firmware and refuses any
image that does not match. The source code is not published here.

Code generated with Claude (Anthropic). Independent project, not affiliated with Devialet.
