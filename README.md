Hazırlanan beş benchmark veri setini ve beraberindeki orijinal dokümantasyonları incele. Mevcut decision modellerinin tamamını, her benchmarkın kendi görev tanımına ve etiketlerine uygun şekilde değerlendir.

- Bütün modelleri aynı örnekler ve eşdeğer karar kriterleriyle test et.
- Model mimarisine uygun inference yöntemini kullan; gereksiz reasoning veya açıklama üretimi isteme.
- Ground truth ve cevabı ele veren metadata alanlarını model girdisine dahil etme.
- Accuracy, Macro F1, sınıf bazlı Precision, Recall, F1 ve Confusion Matrix hesapla. Uygun benchmarklarda FNR, FPR ve Ordinal MAE; olasılık çıktısı mevcutsa Brier Score ve ECE hesapla.
- Ortalama, P50 ve P95 inference süresini, throughput ve VRAM tüketimini ölç.
- GPU kaynaklarını verimli kullanmak için uygun batch inference uygula.
- %95 bootstrap güven aralıklarını hesapla.
- Ham tahminleri, metrikleri ve model karşılaştırmalarını kaydet.

Veri setlerini ve ground truth etiketlerini değiştirme. İnternet erişimi gerektirmeden mevcut dosyalar üzerinden çalış. Komutları çalıştırma, yalnızca sınıflandır. Sonuçları benchmark bazında karşılaştırmalı tablolarla raporla; alt örneklem kullanımını, karşılaşılan sorunları ve değerlendirme sınırlılıklarını belirt.
