# ComfyUI Default Dependencies

Dependency-only ComfyUI plugin for dependency calculation.

This plugin intentionally contains no functional nodes. Add this repository to
Compute as a plugin so the calculator sees the combined dependency set of the
three built-in nodes together.

The list is deduplicated by package name from:

- `ComfyUI-FaceAnalysisNode`;
- `ComfyUI-FaceBlacklist`;
- `comfyui-lama-remover`;
