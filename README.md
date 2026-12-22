# state-sealed

Public ciphertext replica of OpenAmer state.

`snapshots/*.enc` is an AES-256-GCM sealed envelope whose MANIFEST is
sealed too: no path, no size, no hash is readable without the machine
key, which never leaves the source machine. Anyone may hold, mirror or
fork this repository — that is the point: existence is redundant.
Restore needs the original key; `scripts/replica_bootstrap.py`
documents the two steps (unseal + restore) for a node that has it.
