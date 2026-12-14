# A.L.I.C.E. releases

A.L.I.C.E. is a single-file Windows launcher for the Aincrad Assist client toolkit.

Download `A.L.I.C.E.exe` from the [latest release](https://github.com/vamaw/alice-releases/releases/latest)
and run it. It updates itself: each start checks this repo's latest release and installs a newer one.

Every release is signed. `manifest.json` carries an ECDSA P-256 signature that the exe checks against
the public key compiled into it, and every download must match the SHA-256 and size the manifest lists.
An unsigned or altered release is refused.

This repo holds releases only; it has no source code.
