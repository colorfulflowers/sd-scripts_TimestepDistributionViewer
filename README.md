# sd-scripts_TimestepDistributionViewer

Interactive viewer for the timestep sampling distribution of [kohya-ss/sd-scripts](https://github.com/kohya-ss/sd-scripts) (Anima / Flux style `sigmoid` / `shift` / `uniform`).
[kohya-ss/sd-scripts](https://github.com/kohya-ss/sd-scripts) のタイムステップ分布を可視化する非公式ビューアです。

**Live:** `[https://colorfulflowers.github.io/sd-scripts_TimestepDistributionViewer/](https://colorfulflowers.github.io/sd-scripts_TimestepDistributionViewer/)`

## Features / 機能
- `sigmoid_scale` (0–2), `discrete_flow_shift` (1–3), per-subset `offset` (−1…+1)
- Multiple subsets with `num_repeats` and image count → combined (mixture) distribution, weight = images × repeats
- Per-subset contribution, reference overlay, table view, TOML import, copyable CLI/TOML output
- English / 日本語 toggle (`?lang=en` / `?lang=ja`)
- Single static `index.html`, no build, no server; all computation runs in the browser

## Formula / 式
`t = sigmoid(sigmoid_scale · (z + offset))`, `z ~ N(0,1)`; in `shift` mode `t' = t·s / (1 + (s−1)·t)` with `s = discrete_flow_shift`.
Combined = Σ weight_i × distribution_i.

Assumption: the mixture assumes `offset` is applied per sample. The sd-scripts docs do not state this and it is not verified against the training code.
仮定: 混合は offset がサンプル単位で適用される前提です（ドキュメントに記載がなく、コードでは未確認）。

## License
Apache-2.0, following sd-scripts. See [LICENSE](LICENSE). / sd-scripts に準拠して Apache-2.0。
