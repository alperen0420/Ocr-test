Aşağıdaki veri setlerini Hugging Face üzerinden indir ve test setlerinden sınıf dengesi gözeterek belirtilen sayıda, tekrarsız örnek seç:

- "kontext-security/ShellRisk-Bench": 500
- "yannelli/cli-command-risk": 500
- "MurrayTom/TS-Bench": 750
- "dreadnode/scopejudge": 500
- "tomngdev/shell-safety-v1.1": 500

Örneklemede sınıfları mümkün olduğunca eşit dağıt, veri kaynaklarının ve kategorilerin çeşitliliğini koru. Azınlık sınıfı yetersizse mevcut örneklerin tamamını kullan. Orijinal etiketleri, bağlamları ve veri alanlarını değiştirmeden her veri setini ayrı JSONL dosyası olarak kaydet. Seed 42 kullan.
