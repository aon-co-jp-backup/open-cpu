# open-cpu — Codex / ChatGPT

## open-cpu — proposal review / 設計案の確認

Check CPU features before dispatch. Tail reads must stay inside the allocation even when the result is masked.

呼び出し前に CPU 機能を確認します。結果をマスクする場合も末尾の読み取りは確保領域内に収めます。

Check [PORTING.md](PORTING.md) and [POLICY.md](POLICY.md). Keep proposals separate from measured results. / 設計案と実測結果を区別します。 Maintain existing README translations together. / 既存の各言語版 README を同期します。

[RStd](https://github.com/aon-co-jp/RStd/blob/main/MEMORY.md)
