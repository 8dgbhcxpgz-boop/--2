# Canonical master reference

## Canonical file

`references/MASTER_FACE.jpg`

This path is reserved for the user's approved master image. It must contain the actual image file, not a placeholder or a textual description.

## Identity hierarchy

1. `MASTER_FACE.jpg` — only canonical face/identity anchor.
2. Supporting profile, pose, and body images — secondary structural references only.
3. Generated outputs — never become master references automatically.

## Platform access rule

A public GitHub URL is a storage location, not proof that Gemini, Muse, or another assistant has loaded the image pixels. Each platform must either retrieve and inspect the actual image or have the user attach it directly in that workspace.

## Current verification status

The file path is defined, but the image upload must be separately verified in the repository before this package can claim that the master image is included. Until then, identity continuity is not locked by repository assets alone.

## Privacy

The repository is public. Any image committed here is publicly accessible. Do not place private, identifying, or sensitive personal images in this repository unless the user explicitly accepts public exposure.
