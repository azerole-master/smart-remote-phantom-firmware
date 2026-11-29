# Smart Remote Phantom — firmware

Firmware images of **Smart Remote Phantom** by Azerole, a web remote for Devialet Phantom
speakers. The boxes fetch them from here when you tap
**⚙ → Appareil → Rechercher une mise à jour**.

- `manifest-<model>.json`: latest version for that hardware model (version, URL, size,
  SHA-256, notes, ECDSA P-256 signature).
- `firmware/`: the images.

Each box checks the signature with the public key built into its firmware and refuses any
image that does not match. The source code is not published here.

Code generated with Claude (Anthropic). Independent product, not affiliated with Devialet.
