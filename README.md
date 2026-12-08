# Megiste Studio models

Model files our Blender add-ons download on first use. Each add-on checks every file against a SHA-256 it ships with, so a changed file is refused.

## SAM 3D Body (vith)

Used by Make It Alive for "Sharper 3D poses" in Copy Pose.

- Made by Meta: https://github.com/facebookresearch/sam-3d-body
- Licence: SAM License, copy in [SAM-LICENSE.txt](SAM-LICENSE.txt) and in the release
- Files are in the release `sam-3d-body-vith`, split into parts under 250 MB. Join the parts in order to get `model.ckpt` and `assets/mhr_model.pt`.
- MHR body model: Apache 2.0

These are unmodified copies of Meta's files. We didn't train or change them.
