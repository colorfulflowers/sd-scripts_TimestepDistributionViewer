# sd-scripts_TimestepDistributionViewer

Interactive viewer for the timestep sampling distribution of [kohya-ss/sd-scripts](https://github.com/kohya-ss/sd-scripts) (Anima / Flux style `sigmoid` / `shift` / `uniform`).
[kohya-ss/sd-scripts](https://github.com/kohya-ss/sd-scripts) のタイムステップ分布を可視化する非公式ビューアです。

**Live:** [https://colorfulflowers.github.io/sd-scripts_TimestepDistributionViewer/](https://colorfulflowers.github.io/sd-scripts_TimestepDistributionViewer/)

## Features / 機能
- `sigmoid_scale` (0–2), `discrete_flow_shift` (1–3), per-subset `offset` (−1…+1)
- Multiple subsets with `num_repeats` and image count → combined (mixture) distribution, weight = images × repeats
- Per-subset contribution, reference overlay, table view, TOML import, copyable CLI/TOML output
- English / 日本語 toggle (`?lang=en` / `?lang=ja`)
- Single static `index.html`, no build, no server; all computation runs in the browser

## Formula / 式
`t = sigmoid(sigmoid_scale · (z + offset))`, `z ~ N(0,1)`; in `shift` mode `t' = t·s / (1 + (s−1)·t)` with `s = discrete_flow_shift`.
Combined = Σ weight_i × distribution_i.

Verified against the sd-scripts source (`anima_train_network.py`, `library/flux_train_utils.py`): `offset` is applied per sample (each image uses its own subset's offset), and it is added before `sigmoid_scale` is applied, so the effective bias is `sigmoid_scale × offset`.  
sd-scripts のソースで確認済み: offset はサンプル単位で適用され、sigmoid_scale を掛ける前に加わります（実効の偏り = sigmoid_scale × offset）。

## Tips
By creating multiple datasets with the same content but different directory names, you can flexibly define the range of　timestep　sampling used. Enjoy—and happy training!  
内容は同一のディレクトリ名が異なるデータセットを複数作成することで、使用するタイムステップ・サンプリングの範囲を柔軟に定義できます。それでは、ぜひ活用して、楽しいトレーニングを！

## License
Apache-2.0, following sd-scripts. See [LICENSE](LICENSE). / sd-scripts に準拠して Apache-2.0。
