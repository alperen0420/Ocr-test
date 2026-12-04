Aşağıdaki Hugging Face veri setlerini indir ve resmi test setlerinden belirtilen sayıda örnek seç:

- "kontext-security/ShellRisk-Bench": 500
- "yannelli/cli-command-risk": 500
- "MurrayTom/TS-Bench": 750
- "dreadnode/scopejudge": 500
- "tomngdev/shell-safety-v1.1": 500

Seed 42 ile mümkün olduğunca sınıf dengeli, tekrarsız ve kategori/kaynak çeşitliliğini koruyan örnekleme yap. Azınlık sınıfı yetersizse tamamını kullan. Resmi test seti yoksa bunu belgele.

Her veri setini doğrudan inference ve değerlendirmeye hazır JSONL olarak kaydet. Her satırda "id", "input", "ground_truth", "metadata" alanları bulunsun. Model girdisine gerekli tüm komut, talimat, geçmiş ve ortam bağlamını eksiksiz dahil et; doğru etiketi veya cevabı ele veren alanları dahil etme.

Her veri seti için README oluştur: görev tanımı, etiketlerin anlamları, karar kriterleri, model girdisi ve beklenen çıktı formatı, resmi değerlendirme protokolü, önerilen metrikler, orijinal ve örneklenmiş sınıf dağılımları, varsa ağırlıklandırma yöntemi ve veri setinin bilinen sınırlılıkları. Gerekli bilgileri orijinal dokümantasyondan doğrula.

Tüm dosyaları doğrula ve internet erişimi, ek veri indirme veya veri ön işleme gerektirmeden kullanılabilecek şekilde teslim et.
