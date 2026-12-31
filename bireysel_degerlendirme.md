# Görev 4: Bireysel Değerlendirme Soruları

- **Öğrenci Grubu:** Çift (Hedef: `K`, Kapalı bağlantı: `D – K`)

## 1. Tabela tanıma için makine öğrenmesi türü
**Denetimli Öğrenme (Supervised Learning – Çok Sınıflı Görüntü Sınıflandırma)** kullanılmalıdır. Etiketli tabela görselleri (`G`, `D`, `A`, `K`, `L`, `O`) ile eğitilen model, yeni görüntüleri bu sınıflara ayırır.

## 2. CNN ve aktarımlı öğrenmenin kullanımı
**CNN (Evrişimli Sinir Ağları)** kenar, yazı tipi, renk bloğu ve ok simgesi gibi görsel özellikleri çıkarır. **Aktarımlı öğrenme (Transfer Learning)** ile önceden eğitilmiş bir modelin temel görsel katmanları korunur ve yalnızca kampüs tabelalarına özgü son katman ince ayar (fine-tuning) yapılır. Böylece az veriyle yüksek doğruluk ve düşük gecikme elde edilir.

## 3. ELIZA (1966) ile günümüz büyük dil modelleri arasındaki temel fark
ELIZA el yazımı desen eşleştirme ve kural şablonlarına dayanır; bağlamı derinlemesine tutamaz ve yeni senaryolara genellenemez. Günümüz büyük dil modelleri geniş veriden istatistiksel temsil öğrenir, çok turlu bağlamı korur ve esnek yanıt üretir; ancak deterministik değildir ve doğrulamasız halüsinasyon üretebilir.

## 4. Kampüs rehberinde kural tabanlı sistemlerin tercih edileceği durumlar
- Kapalı bağlantıların (`D – K`) kesin dışlanması gereken güvenlik/erişilebilirlik kurallarında.
- Eşit maliyetli grafta **BFS** ile en kısa rota garantisi gereken durumlarda.
- Hedef belirtilmediğinde varsayım yapmadan sabit netleştirici soru sorma adımlarında.
- Denetlenebilirlik ve kurumsal uyumluluk gerektiren karar noktalarında.

## 5. Yanlış yönlendirmenin önlenmesi
- Rota hesabını metin tahmininden ayırıp doğrulanmış kampüs grafı ve BFS çıktısına bağlamak.
- Negatif kısıtlar ve açık red kuralları tanımlamak.
- Güven eşiği (%80) ile çoklu doğrulamayı (ikinci kare, QR/NFC veya rota tutarlılık kontrolü) birlikte kullanmak.

## 6. Kişisel verilerin korunması
- Görüntüden yalnızca tabela bölgesini kırpmak; yüz, plaka veya kimlik verisini toplamamak/bulanıklaştırmak.
- Mümkün olduğunda cihaz içi (edge) anlık işleme yapmak.
- Sorgu ve konum kayıtlarını anonimleştirmek, saklama süresini sınırlamak ve KVKK/GDPR uyumlu aydınlatma metni sunmak.

## 7. Deneylerde karşılaşılan en önemli hata
Kaynakta olmayan varlıklar ve kapalı bağlantılar için ikna edici ama yanlış rota üretilmesi (Prompt 1'deki kantin ve hatalı bağlantı çıktıları) ile tabela modelinde **yüksek güven skorlu yanlış sınıflandırmadır** (Örnek 2: `L → K`, %84).

## 8. İnsan kontrolüne (Human-in-the-Loop) ihtiyaç duyulan durumlar
- Güven skorunun **%80'in altında** kaldığı tahminlerde (Örnek 4 ve Örnek 6).
- Model çıktısının harita veya kapalı bağlantı bilgisiyle çeliştiği durumlarda (Örnek 2 benzeri sessiz hatalar).
- Acil durum, engelli erişimi, güvenlik uyarısı veya haritada tanımlı olmayan özel taleplerde.
