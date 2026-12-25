# ローカルLLM VRAM計算機

パラメータ数と量子化から、ローカルLLMに必要なVRAMと、メモリ帯域から見た生成速度の目安を、スペック表の数字から見積もる計算機です。

- すべて**見積もり**で、実測ではありません。外れる条件はページ内にまとめています
- モデル一覧の値は Hugging Face の各モデルカードと config.json から取得（2026年10月確認。Qwen4 35B-A3B・Nemotron 3.5 Bolt E2B・Muse Glimmer 1.5・Nemotron Cascade 3・Nemotron Dory 2.0・Mistral 5 Nano は2026年12月に追加）
- 手持ちGPUの容量は、ボタン（6〜128GB）のほか数値の直接入力に対応。統合メモリ機（DGX Spark・Ryzen AI Max・Mac など）はOS分を差し引けます
- 「余裕を持って使える会話の長さ」の逆算、量子化ごとの必要VRAM比較、会話の記憶（KVキャッシュ）の量子化（q8_0・q4_0）と同時に動かす会話の数の補正に対応
- 1枚のHTMLで動きます。入力内容はどこにも送信されません
