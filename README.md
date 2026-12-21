# Open model runnability

One table of open-weight model releases and what you actually need to run them: measured weight sizes, licence, quantized builds, the hardware the lab claims, and the API price where there is one.

The data is [`models.csv`](models.csv). It is maintained alongside the AI Unpacks newsletter, [aiunpacks.substack.com](https://aiunpacks.substack.com).

## Columns

| Column | Meaning |
| --- | --- |
| `model`, `lab`, `release_date` | The release as the lab names it, and the day the lab announced it. |
| `params_total_b`, `params_active_b` | Parameters in billions, from the model card. Active is what runs per token for a mixture-of-experts model. |
| `license` | The licence on the weights. |
| `weights_gb`, `weights_gib` | Size of the published weight files. Decimal GB and binary GiB, because they differ by about 7%. |
| `precisions_published` | The precision the lab ships in the main repository. |
| `quant_builds_published` | Quantized builds the lab publishes, with measured size. Third-party quants are not listed. |
| `lab_hardware_claim` | What the lab says it runs on. |
| `fits_24gb` | Whether the published weight files fit in 24 GB of VRAM. |
| `hosted_api`, `api_input_usd_per_mtok`, `api_output_usd_per_mtok` | Whether there is an API, and its price per million tokens. |
| `primary_source` | The repository the numbers were read from. |
| `notes` | Context and caveats for the row. |

## How the numbers were measured

- **Weight size** is the sum of every `.safetensors` or `.gguf` file in the published repository, read from Hugging Face's file listing on the date in the row. `weights_gb` is decimal (10^9 bytes). `weights_gib` is binary (2^30 bytes), the unit `nvidia-smi` and most memory calculators use.
- **Quantized builds** are measured the same way when the lab publishes them as separate repositories, and the size is written next to the build in the same column.
- **Parameters, licence, precision and claimed hardware** come from the model card and the lab's own announcement. They are not measured here.
- **`fits_24gb`** means the published weight files fit inside 24 GB of VRAM. It does not include KV cache or activations, so a "yes" still leaves less room for context than the number suggests.
- **API price** is the lab's first-party price per million tokens on the date measured, standard tier. Where a provider charges peak and off-peak rates, both are in `notes`.
- **`unmeasured`** means the published files could not be read, for example a gated repository. Those cells are marked rather than filled in with an estimate.

## Limits

- Claimed hardware is the lab's claim. Nothing here was benchmarked.
- Sizes are weights only. A model whose weights fit in 24 GB can still be unusable at long context on that card.
- The table tracks the releases the newsletter covers, not every open-weight model.
- Prices and repository access change. Each row records what was true on the date it was measured.

Corrections and additions: open an issue.
