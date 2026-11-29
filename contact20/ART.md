# Contact 20 · Act plates

Five portrait backgrounds, independently diffused from noise. All generation ran on the local NVIDIA Orin using the `orin-comfyui` workflow, ComfyUI 0.46.0 and `sd_turbo.safetensors` (fp16 inference). No reference images, cloud generation or publication.

## Prompt record

For each act, the positive prompt is the quoted scene followed by one space and the shared suffix below.

| File | Seed | Local ComfyUI prompt ID | Scene |
|---|---:|---|---|
| [act1.jpg](art/act1.jpg) | 3820101 | `caf16545-fd76-4fbe-b9e3-c649edfe28e7` | “Airborne islands of branching vermilion sea fans swept sideways by wind, glowing pink coral tips rooted on levitating black cliffs, deep petrol turquoise atmospheric gulf.” |
| [act2.jpg](art/act2.jpg) | 3820102 | `27ab6d5f-b271-4368-b28c-6d93d6be7e11` | “Desolate ultramarine moon, colossal eroded basalt arches spanning a shadowed crater, a thin cobalt rim of light and small icy crescent in a midnight sky.” |
| [act3.jpg](art/act3.jpg) | 3820103 | `7e3d94b8-dac4-43c5-a01b-e30cb0c340a7` | “Extraterrestrial orchard, rows of crooked ink-black trees laden with translucent golden lantern fruit, amber leaf canopies high at the edges, quiet smoky path.” |
| [act4.jpg](art/act4.jpg) | 3820104 | `6d41fb80-8f96-47b8-9349-ad03d4e37e39` | “Lilac salt lakes, jagged violet salt spires at the shore, immense spectral ribbons of mint and lavender aurora overhead mirrored in dark still brine.” |
| [act5.jpg](art/act5.jpg) | 3820105 | `9f0036d9-6b7c-4c57-8278-aa285df188c7` | “Cosmic cradle of curved obsidian ribs holding one luminous emerald worldseed, green planetary egg against a copper dawn, distant bronze horizon across space.” |

**Shared suffix:** `Portrait alien landscape diorama, layered gouache cut-paper silhouettes, atmospheric depth, luminous outer edges framing a quiet dark center, full bleed, wordless.`

**Negative prompt supplied:** `text, typography, letters, logo, watermark, signature, frame, interface` (CFG 1.0; visual inspection, not negative guidance, was the text check).

## Render and export

384 × 512 empty latent, batch 1; KSampler, Euler ancestral, normal schedule, 4 steps, CFG 1.0, denoise 1.0. VAE decode → local WebSocket PNG in memory → RGB JPEG, progressive, optimized, quality 83. A soft elliptical mask blends each center with a darker, 3 px Gaussian-blurred copy to quiet the play area without dimming the edge silhouettes.

**Inspection:** Reviewed all five exports together. A signature-like mark in the orchard's lower left was removed by cropping the first export to `(30, 0, 354, 432)` and resizing to 384 × 512 with Lanczos before re-exporting. The revised orchard was checked separately. No visible lettering remains on the plates.
