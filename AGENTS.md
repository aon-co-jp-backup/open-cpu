# open-cpu — Codex / ChatGPT

## open-cpu — proposal review / 設計案の確認

Check CPU features before dispatch. Tail reads must stay inside the allocation even when the result is masked.

呼び出し前に CPU 機能を確認します。結果をマスクする場合も末尾の読み取りは確保領域内に収めます。

Check [PORTING.md](PORTING.md) and [POLICY.md](POLICY.md). Keep proposals separate from measured results. / 設計案と実測結果を区別します。 Maintain existing README translations together. / 既存の各言語版 README を同期します。

[RStd](https://github.com/aon-co-jp/RStd/blob/main/MEMORY.md)

## Open choice / 未決の選択肢

Compare a single approach with a hybrid and selective reuse. Explain the added maintenance cost for solo and team projects. Keep the following trial provisional. / 単独採用、併用、長所だけを取り入れる案を比較し、個人・チーム別に保守負担を示します。以下は未決の試行案です。

Measure the crossover by CPU and input size. Keep scalar fallback and require matching results on boundary lengths.

CPU と入力長ごとに逆転点を測り、スカラー経路を残して境界長での結果一致を必須とします。
