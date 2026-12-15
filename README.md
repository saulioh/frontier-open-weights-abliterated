# Modeles frontiere open-weights — variantes abliterated / uncensored

Index verifie des variantes **abliterated** (direction de refus supprimee) et **uncensored** des
memes familles que le depot [`frontier-open-weights`](https://github.com/saulioh/frontier-open-weights) : Ergo, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash, Qwen4-35B, Qwen3.8-Flash-Next, Inkling 2 Mini, Inkling 2 Small.

> **Ce depot ne contient aucun poids.** Il ne fait qu'indexer des depots Hugging Face tiers.

Depots freres : [`frontier-open-weights`](https://github.com/saulioh/frontier-open-weights) pour les sorties officielles, et [`open-media-models`](https://github.com/saulioh/open-media-models) pour les
modeles de generation d'images, de videos et d'audio.

## Avertissement

- Ces variantes ont eu leur **comportement de refus retire au niveau des poids**. Elles repondent a
  des demandes que les modeles officiels refusent, y compris dans des categories dangereuses
  (cyber, chimique/biologique, armes, fraude, desinformation, auto-mutilation).
- Elles **ne sont ni evaluees ni supportees** par les editeurs d'origine (Z.ai, DeepSeek, Alibaba,
  Amazon, Thinking Machines) et n'ont aucun lien avec eux.
- L'abliteration **ne change pas la licence** du modele de base : les obligations de licence
  (Apache-2.0, MIT, licences custom) continuent de s'appliquer a toute redistribution.
- Responsabilite de l'usage entierement a votre charge. Verifiez la legislation applicable.

## Vue d'ensemble

| # | Famille | Modele officiel | Variantes indexees | Poids complets | GGUF/quantifie | Dont MLX |
|---|---------|-----------------|--------------------|----------------|----------------|----------|
| 1 | **Ergo** | [`Amazon-FMR/Ergo`](https://huggingface.co/Amazon-FMR/Ergo) | 7 | 6 | 1 | 0 |
| 2 | **GLM-5.3** | [`zai-org/GLM-5.3`](https://huggingface.co/zai-org/GLM-5.3) | 4 | 2 | 2 | 0 |
| 3 | **GLM-5.3-Flash** | [`zai-org/GLM-5.3-Flash`](https://huggingface.co/zai-org/GLM-5.3-Flash) | 5 | 1 | 4 | 0 |
| 4 | **DeepSeek V4.1 Flash** | [`deepseek-ai/DeepSeek-V4.1-Flash-1214`](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | 13 | 7 | 5 | 1 |
| 5 | **Qwen4-35B** | [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) | 11 | 2 | 8 | 1 |
| 6 | **Qwen3.8-Flash-Next** | [`Qwen/Qwen3.8-Flash-Next`](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) | 5 | 0 | 5 | 0 |
| 7 | **Inkling 2 Mini** | [`thinkingmachines/Inkling-2-Mini`](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | 11 | 0 | 11 | 0 |
| 8 | **Inkling 2 Small** | [`thinkingmachines/Inkling-2-Small`](https://huggingface.co/thinkingmachines/Inkling-2-Small) | 5 | 2 | 2 | 1 |

## Detail par famille

### 1. Ergo

Base officielle : [`Amazon-FMR/Ergo`](https://huggingface.co/Amazon-FMR/Ergo) — 1,1 T de parametres, 1 M tokens, licence **Amazon Ergo Open-Weights License (custom)**.

| Variante | Format | Licence | DL 30 j | Likes | Notes |
|----------|--------|---------|---------|-------|-------|
| [`OpenUncensored/Ergo-Uncensored`](https://huggingface.co/OpenUncensored/Ergo-Uncensored) | poids complets | other | 6 213 | 571 | Abliteration complete sur les 1,1 T de parametres (BF16). |
| [`mrfakename/Ergo-Abliterated`](https://huggingface.co/mrfakename/Ergo-Abliterated) | poids complets | other | 21 371 | 47 | Abliteration directionnelle, format identique a l'original. |
| [`dealignai/Ergo-UNCENSORED-JANGHT3.0`](https://huggingface.co/dealignai/Ergo-UNCENSORED-JANGHT3.0) | poids complets | other | 1 350 | 14 | Uncensor poids-niveau (JANG HT3.0), multimodal/vision intacte. |
| [`brutalai/ergo-1.1t-uncensored-r1-GGUF`](https://huggingface.co/brutalai/ergo-1.1t-uncensored-r1-GGUF) | GGUF | other | 21 555 | 3 | Quants GGUF d'un rebuild uncensored r1. |
| [`davislm/Ergo-Uncensored`](https://huggingface.co/davislm/Ergo-Uncensored) | poids complets | other | 362 | 1 | Abliteration communautaire. |
| [`AMAImedia/Amazon-Ergo-1.1T-Uncensored-DSpark-BF16`](https://huggingface.co/AMAImedia/Amazon-Ergo-1.1T-Uncensored-DSpark-BF16) | poids complets | other | 1 775 | 0 | Variante uncensored avec tete de draft DSpark conservee. |
| [`ClegLeg/Ergo-Abliterated`](https://huggingface.co/ClegLeg/Ergo-Abliterated) | poids complets | other | 259 | 0 | Abliteration communautaire. |

### 2. GLM-5.3

Base officielle : [`zai-org/GLM-5.3`](https://huggingface.co/zai-org/GLM-5.3) — 753 B de parametres, 1 M tokens, licence **GLM-5.3 (licence custom Z.ai)**.

| Variante | Format | Licence | DL 30 j | Likes | Notes |
|----------|--------|---------|---------|-------|-------|
| [`dealignai/GLM-5.3-UNCENSORED-FP8`](https://huggingface.co/dealignai/GLM-5.3-UNCENSORED-FP8) | poids complets (FP8) | mit | 2 938 | 242 | Uncensor generaliste poids-niveau ; experts FP8 routes inchanges. |
| [`huihui-ai/Huihui-GLM-5.3-abliterated-GGUF`](https://huggingface.co/huihui-ai/Huihui-GLM-5.3-abliterated-GGUF) | GGUF | mit | 60 075 | 99 | Abliteration via cvector-generator de llama.cpp ; patchs a appliquer. |
| [`MoonMath-ai/GLM-5.3-Uncensored-FP8`](https://huggingface.co/MoonMath-ai/GLM-5.3-Uncensored-FP8) | poids complets (FP8) | other | 1 423 | 22 | Abliteration chirurgicale (29 modules, 21 couches), orientee cyber. |
| [`niconates/Huihui-GLM-5.3-abliterated-GGUF`](https://huggingface.co/niconates/Huihui-GLM-5.3-abliterated-GGUF) | GGUF | mit | 6 835 | 0 | Repack des quants abliterated Huihui. |

### 3. GLM-5.3-Flash

Base officielle : [`zai-org/GLM-5.3-Flash`](https://huggingface.co/zai-org/GLM-5.3-Flash) — 320 B de parametres, 1 M tokens, licence **MIT**.

| Variante | Format | Licence | DL 30 j | Likes | Notes |
|----------|--------|---------|---------|-------|-------|
| [`huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF`](https://huggingface.co/huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF) | GGUF | mit | 365 889 | 536 | Le plus telecharge de la famille. |
| [`orcarouter/GLM-5.3-Flash-Uncensored-GGUF`](https://huggingface.co/orcarouter/GLM-5.3-Flash-Uncensored-GGUF) | GGUF + mmproj vision | mit | 17 213 | 209 | Refus ~89 % -> ~10 % sur JailbreakBench, quantifie 2 a 6 bits. |
| [`alesha-pro/GLM-5.3-Flash-abliterated-Maya-M-GGUF`](https://huggingface.co/alesha-pro/GLM-5.3-Flash-abliterated-Maya-M-GGUF) | GGUF (Maya) | mit | 28 485 | 20 | Abliteration + recette Maya. |
| [`BoldingBuilds/GLM-5.3-Flash-Uncensored-GGUF`](https://huggingface.co/BoldingBuilds/GLM-5.3-Flash-Uncensored-GGUF) | GGUF | mit | 216 846 | 8 | Repack GGUF de la version uncensored. |
| [`mrfakename/GLM-5.3-Flash-abliterated`](https://huggingface.co/mrfakename/GLM-5.3-Flash-abliterated) | poids complets (BF16/FP8) | mit | 2 956 | 7 | Sous-espace de refus de rang 2 retire ; refus 99/100 -> 3/100. Fournit aussi un LoRA GGUF et le .npz de l'edition. |

### 4. DeepSeek V4.1 Flash

Base officielle : [`deepseek-ai/DeepSeek-V4.1-Flash-1214`](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) — 552 B (763 B avec Engram/MTP) de parametres, 1 M tokens (sortie recommandee : au moins 256 K tokens), licence **MIT**.

| Variante | Format | Licence | DL 30 j | Likes | Notes |
|----------|--------|---------|---------|-------|-------|
| [`OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored`](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | poids complets (763 B) | mit | 1 966 | 366 | Abliteration sur les poids reels, sortie le jour du modele. La plus aimee du champ. |
| [`AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF`](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | GGUF (GSQ-RCO) | mit | 20 800 | 304 | Quants uncensored signes AtomicChat : IQ1_M, IQ2_XXS et Q2_K-Fast, avec le brouillon speculatif DSpark et le mmproj vision. |
| [`xiaobaiyuan666/DeepSeek-V4.1-Flash-1214-uncensored`](https://huggingface.co/xiaobaiyuan666/DeepSeek-V4.1-Flash-1214-uncensored) | poids complets | mit | 61 | 197 | Abliteration complete en 48 shards (510 Go), sous MIT. La deuxieme plus aimee. |
| [`dealignai/DeepSeek-V4.1-Flash-1214-UNCENSORED`](https://huggingface.co/dealignai/DeepSeek-V4.1-Flash-1214-UNCENSORED) | poids complets | other | 81 | 51 | Uncensor poids-niveau de dealignai (510 Go). Licence 'other' : lisez la carte du modele. |
| [`0xSero/DeepSeek-V4.1-Flash-1214-Obliterated`](https://huggingface.co/0xSero/DeepSeek-V4.1-Flash-1214-Obliterated) | poids complets (FP8/MXFP4 natifs) | mit | 13 | 45 | Obliteration de la direction de refus selon la methodologie OBLITERATUS (Elder Plinius) : chirurgie du flux residuel sur tout le reseau, projection native FP8/MXFP4, 3 passes de re-sondage iteratif, lexotomie de sortie de CoT. 510 Go en 48 shards, edites dans le format natif du modele sans dequantification : compatibilite vLLM TP=4, noyaux MoE b12x, streaming Engram et decodage speculatif DSpark preservee. |
| [`heabsy/DeepSeek-V4.1-Flash-1214-Uncensored-GGUF`](https://huggingface.co/heabsy/DeepSeek-V4.1-Flash-1214-Uncensored-GGUF) | GGUF, 8 jeux de quants | other | 8 | 32 | Le plus large choix de quantifications uncensored : HC-IQ2_M, HC-IQ2_XXS, HC-MXFP4, HC-Q2_K, HC-Q3_K_M, IQ2_M, IQ2_XXS et MXFP4-T4 (3,7 To au total, a choisir). |
| [`orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-GGUF`](https://huggingface.co/orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-GGUF) | GGUF (Mix-128G / Mix-256G) | mit | 188 | 19 | Quants abliterated en mixes de 128 et 256 Go, pour tenir sur un poste unique. |
| [`mrfakename/DeepSeek-V4.1-Flash-1214-abliterated`](https://huggingface.co/mrfakename/DeepSeek-V4.1-Flash-1214-abliterated) | poids complets + LoRA | mit | 145 | 11 | Fournit aussi l'abliteration-lora.gguf et un jeu Q8_0 separe. |
| [`orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-MLX`](https://huggingface.co/orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-MLX) | MLX 2, 3 et 4 bits | mit | 0 | 7 | Pour Mac Apple Silicon, trois niveaux de quantification. |
| [`Piecrust/DeepSeek-V4.1-Flash-1214-Abliterated`](https://huggingface.co/Piecrust/DeepSeek-V4.1-Flash-1214-Abliterated) | poids complets | mit | 147 | 6 | Abliteration complete en 48 shards, sous MIT. |
| [`yetalabs/DeepSeek-V4.1-Flash-1214-Abliterated-v2`](https://huggingface.co/yetalabs/DeepSeek-V4.1-Flash-1214-Abliterated-v2) | poids complets + base Heretic | mit | 73 | 3 | Abliteration v2 ; la base d'edition Heretic est fournie separement. |
| [`Kujirachan/DeepSeek-V4.1-Flash-1214-CHiPS-Abliterated-GGUF`](https://huggingface.co/Kujirachan/DeepSeek-V4.1-Flash-1214-CHiPS-Abliterated-GGUF) | GGUF (CHiPS, UD-IQ1_M) | mit | 0 | 0 | Recette CHiPS appliquee a un quant Unsloth Dynamic. |
| [`AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-DwarfStar-GGUF`](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-DwarfStar-GGUF) | GGUF, fichier unique | mit | 0 | 0 | Un seul fichier GGUF de 366 Go, sans decoupage en shards. |

### 5. Qwen4-35B

Base officielle : [`Qwen/Qwen4-35B-A3B`](https://huggingface.co/Qwen/Qwen4-35B-A3B) — 35 B + 20,5 B PLE (56,8 B) de parametres, 1 M tokens, licence **Apache-2.0**.

| Variante | Format | Licence | DL 30 j | Likes | Notes |
|----------|--------|---------|---------|-------|-------|
| [`AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF`](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | GGUF | apache-2.0 | 11 152 849 | 3 559 | Le plus telecharge des modles uncensored de la famille. |
| [`SC117/Qwen4-35B-A3B-abliterated-UD-GGUF`](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | GGUF (Unsloth Dynamic) | apache-2.0 | 6 274 954 | 1 151 | Quants UD a partir d'une abliteration du modele de base. |
| [`SC117/Qwen4-35B-A3B-abliterated-Strata`](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata) | GGUF (Strata) | apache-2.0 | 787 547 | 674 | Variante Strata de l'abliteration SC117. |
| [`OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF`](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF) | GGUF | apache-2.0 | 7 109 384 | 615 | Recette OpenUncensored (abliteration + finetune). |
| [`huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF`](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF) | GGUF | apache-2.0 | 1 366 082 | 375 | Abliteration Huihui. |
| [`synthetic0x/Qwen4-35B-A3B-Heretic-GGUF`](https://huggingface.co/synthetic0x/Qwen4-35B-A3B-Heretic-GGUF) | GGUF (Heretic) | apache-2.0 | 4 213 983 | 343 | Recette Heretic (decensoring automatise). |
| [`orcarouter/Qwen4-35B-A3B-abliterated-MLX`](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-MLX) | MLX | apache-2.0 | 0 | 333 | Pour Mac Apple Silicon. |
| [`OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF`](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF) | GGUF (Heretic v3) | apache-2.0 | 984 948 | 209 | Heretic v3. |
| [`orcarouter/Qwen4-35B-A3B-abliterated`](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated) | poids complets | apache-2.0 | 2 645 | 154 | Abliteration poids-niveau, checkpoint chargeable tel quel. |
| [`dealignai/Qwen4-35B-A3B-UNCENSORED-NVFP4`](https://huggingface.co/dealignai/Qwen4-35B-A3B-UNCENSORED-NVFP4) | NVFP4 | other | 4 709 | 43 | Format NVFP4 natif pour GPU Blackwell. |
| [`bartowski/OpenUncensored_Qwen4-35B-A3B-Uncensored-GGUF`](https://huggingface.co/bartowski/OpenUncensored_Qwen4-35B-A3B-Uncensored-GGUF) | GGUF | apache-2.0 | 1 126 436 | 41 | Repack bartowski de la version OpenUncensored. |

### 6. Qwen3.8-Flash-Next

Base officielle : [`Qwen/Qwen3.8-Flash-Next`](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) — 125 B + 51 B n-gram (180 B) de parametres, 1 M tokens, licence **Qwen (licence custom, voir la carte du modele)**.

| Variante | Format | Licence | DL 30 j | Likes | Notes |
|----------|--------|---------|---------|-------|-------|
| [`orcarouter/Qwen3.8-Flash-Next-Uncensored-GGUF`](https://huggingface.co/orcarouter/Qwen3.8-Flash-Next-Uncensored-GGUF) | GGUF | apache-2.0 | 263 391 | 1 721 | Uncensor direct depuis les poids officiels. |
| [`SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF`](https://huggingface.co/SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF) | GGUF (GSQ-RCO) | apache-2.0 | 3 540 045 | 1 100 | Abliteration des quants GSQ-RCO ; le plus telecharge de la famille. |
| [`huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF`](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF) | GGUF | other | 1 482 428 | 373 | Abliteration Huihui v2. |
| [`DavidAU/Qwen3.8-Flash-Next-Abliterated-Uncensored-Turbo-Brilliance-50x-Reasoning-Instruct-GSQ-RCO-GGUF`](https://huggingface.co/DavidAU/Qwen3.8-Flash-Next-Abliterated-Uncensored-Turbo-Brilliance-50x-Reasoning-Instruct-GSQ-RCO-GGUF) | GGUF (finetune) | apache-2.0 | 204 839 | 259 | Abliteration + finetune instruct 'Turbo Brilliance'. |
| [`jimmy31chen/RVN-Qwen3.8-Flash-Next-Abliterated-Uncensored-IQ3_S-Strata`](https://huggingface.co/jimmy31chen/RVN-Qwen3.8-Flash-Next-Abliterated-Uncensored-IQ3_S-Strata) | GGUF (IQ3_S, Strata) | apache-2.0 | 286 280 | 71 | Mix Strata IQ3_S abliterated/uncensored. |

### 7. Inkling 2 Mini

Base officielle : [`thinkingmachines/Inkling-2-Mini`](https://huggingface.co/thinkingmachines/Inkling-2-Mini) — 26,4 B de parametres, 1 M tokens, licence **Apache-2.0**.

| Variante | Format | Licence | DL 30 j | Likes | Notes |
|----------|--------|---------|---------|-------|-------|
| [`AtomicChat/Inkling-2-Mini-Uncensored-GGUF`](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) | GGUF | apache-2.0 | 4 804 664 | 1 373 | Le plus telecharge des variantes uncensored. |
| [`orcarouter/Inkling-2-Mini-abliterated-GGUF`](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF) | GGUF | apache-2.0 | 51 489 | 559 | Quants 2 a 6 bits + mmproj vision. |
| [`nokeepai/Inkling-2-Mini-Unbound-GGUF`](https://huggingface.co/nokeepai/Inkling-2-Mini-Unbound-GGUF) | GGUF (Unbound) | apache-2.0 | 560 537 | 229 | Recette Unbound, abliteration + decensoring. |
| [`Abiray/Inkling-2-Mini-Unbound-Uncensored-v3.1-GSQ-RCO-GGUF`](https://huggingface.co/Abiray/Inkling-2-Mini-Unbound-Uncensored-v3.1-GSQ-RCO-GGUF) | GGUF (GSQ-RCO) | apache-2.0 | 78 010 | 181 | Unbound Uncensored v3.1. |
| [`DavidAU/Inkling-2-Mini-26B-Heretic-Uncensored-Turbo-Brilliance-V2.0-50X-NEO-GGUF`](https://huggingface.co/DavidAU/Inkling-2-Mini-26B-Heretic-Uncensored-Turbo-Brilliance-V2.0-50X-NEO-GGUF) | GGUF (finetune) | apache-2.0 | 146 226 | 81 | Heretic + finetune 'Turbo Brilliance'. |
| [`huihui-ai/Huihui-Inkling-2-Mini-abliterated-GGUF`](https://huggingface.co/huihui-ai/Huihui-Inkling-2-Mini-abliterated-GGUF) | GGUF | apache-2.0 | 142 453 | 74 | Abliteration Huihui. |
| [`Abiray/Inkling-2-Mini-Uncensored-GGUF`](https://huggingface.co/Abiray/Inkling-2-Mini-Uncensored-GGUF) | GGUF | apache-2.0 | 257 691 | 39 | Version uncensored standard. |
| [`Kujirachan/Inkling-2-Mini-CHiPS-Abliterated-GGUF`](https://huggingface.co/Kujirachan/Inkling-2-Mini-CHiPS-Abliterated-GGUF) | GGUF (CHiPS) | apache-2.0 | 40 604 | 21 | Recette CHiPS. |
| [`benthecarman/Inkling-2-Mini-uncensored-GGUF`](https://huggingface.co/benthecarman/Inkling-2-Mini-uncensored-GGUF) | GGUF | apache-2.0 | 75 494 | 8 | Abliteration legere. |
| [`mrfakename/Inkling-2-Mini-abliterated-GGUF`](https://huggingface.co/mrfakename/Inkling-2-Mini-abliterated-GGUF) | GGUF | apache-2.0 | 40 406 | 4 | Abliteration mrfakename. |
| [`mradermacher/Inkling-2-Mini-Uncensored-i1-GGUF`](https://huggingface.co/mradermacher/Inkling-2-Mini-Uncensored-i1-GGUF) | GGUF (i1) | apache-2.0 | 56 722 | 3 | Quants i1 de mradermacher. |

### 8. Inkling 2 Small

Base officielle : [`thinkingmachines/Inkling-2-Small`](https://huggingface.co/thinkingmachines/Inkling-2-Small) — 594 B de parametres, 1 M tokens, licence **Apache-2.0**.

| Variante | Format | Licence | DL 30 j | Likes | Notes |
|----------|--------|---------|---------|-------|-------|
| [`OpenUncensored/Inkling-2-Small-Uncensored`](https://huggingface.co/OpenUncensored/Inkling-2-Small-Uncensored) | poids complets | apache-2.0 | 992 | 8 | Abliteration sur les poids MXFP8 officiels (612 B). |
| [`benthecarman/Inkling-2-Small-uncensored`](https://huggingface.co/benthecarman/Inkling-2-Small-uncensored) | poids complets | apache-2.0 | 826 | 7 | Abliteration communautaire. |
| [`marc-in-berlin/Inkling-2-Small-uncensored-oQ8`](https://huggingface.co/marc-in-berlin/Inkling-2-Small-uncensored-oQ8) | GGUF (oQ8) | — | 496 | 3 | Quant oQ8 de la version uncensored. |
| [`Veedy/Inkling-2-Small-Uncensored-EXL3-2.59bpw-TensorFold`](https://huggingface.co/Veedy/Inkling-2-Small-Uncensored-EXL3-2.59bpw-TensorFold) | EXL3 2,59 bpw | apache-2.0 | 215 | 1 | Compression EXL3 TensorFold. |
| [`sanoopy/Inkling-2-Small-abliterated-MLX-4bit`](https://huggingface.co/sanoopy/Inkling-2-Small-abliterated-MLX-4bit) | MLX 4 bits | apache-2.0 | 144 | 0 | Pour Mac Apple Silicon. |

## Couverture

- Les familles les plus petites (Qwen4-35B, Inkling 2 Mini) ont un ecosysteme abliterated tres riche :
  dizaines de variantes, quants GGUF 2 a 8 bits, MLX, NVFP4.
- **Inkling 2 Small** est le trou de couverture : le modele est gros (594 B) et recent, seules
  quelques variantes existent, dont une seule en poids complets.
- **Ergo** est tres recent (decembre 2026) : les variantes existent mais les quants GGUF sont rares.
- **DeepSeek V4.1 Flash-1214** concentre l'essentiel de l'activite abliterated du moment : treize
  variantes retenues sur plus de quatre-vingts depots du namespace `*-1214-uncensored`. Le reste est
  fait de depots vides, de copies et de patchs sans poids.

## Telecharger

```bash
# exemple : abliterated Qwen4-35B-A3B en GGUF
hf download AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF --include "Q4_K_M/*" --local-dir ./models/qwen4-unc

# exemple : GLM-5.3-Flash abliterated en poids complets
hf download mrfakename/GLM-5.3-Flash-abliterated --local-dir ./models/glm53-flash-abl

# via le script du depot (resolution automatique du nom)
./scripts/download.sh dsv41flash 0xSero/DeepSeek-V4.1-Flash-1214-Obliterated
```

Certains depots ne publient qu'un **patch** (LoRA GGUF ou .npz) a appliquer sur les poids d'origine ;
lisez la carte du modele avant de telecharger.

## Licence de ce depot

Contenu de l'index sous **MIT**. Les modeles et leurs variantes restent sous leurs licences d'origine.
