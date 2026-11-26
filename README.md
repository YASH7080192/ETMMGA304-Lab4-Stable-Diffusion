# ETMMGA304 — Lab 4: Multimodal Prompt-to-Image Generation (Stable Diffusion)

Matched-seed prompt engineering and style ablation experiments using **`stable-diffusion-v1-5/stable-diffusion-v1-5`** and Hugging Face `diffusers` for **ETMMGA304: Generative AI and Its Applications** (MCA — AI & ML, K.R. Mangalam University).

## Repository Contents
- `Lab4_Stable_Diffusion.ipynb` — Complete executed Google Colab (T4 GPU) notebook.
- `lab_outputs/` — 4 matched-seed generated images (`Seeds 42 & 43`) comparing *watercolor illustration* vs. *pencil sketch* styles.

## Key Experimental Findings
- **Matched-Seed Consistency:** Holding seeds constant (`42`, `43`) while changing style descriptors preserved overall library room geometry while cleanly shifting artistic medium and texture.
- **Documented Limitations:** Observed object-drop behavior on `Seed 42` and minor color-leak artifacts in the pencil sketch on `Seed 43`.

## Visual Outputs

| Watercolor (Seed 42) | Watercolor (Seed 43) | Pencil Sketch (Seed 42) | Pencil Sketch (Seed 43) |
| :---: | :---: | :---: | :---: |
| ![P1 S42](lab_outputs/library_prompt_1_seed_42.png) | ![P1 S43](lab_outputs/library_prompt_1_seed_43.png) | ![P2 S42](lab_outputs/library_prompt_2_seed_42.png) | ![P2 S43](lab_outputs/library_prompt_2_seed_43.png) |

## How to Run
1. Upload `Lab4_Stable_Diffusion.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Select **Runtime → Change runtime type → T4 GPU** and run all cells sequentially.

## Author
- **Yashvant Giri** — MCA (AI & ML), K.R. Mangalam University | [@YASH7080192](https://github.com/YASH7080192)
