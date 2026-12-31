# Görev 3: Prompt Deneyleri, Güvenilirlik Karşılaştırması ve İyileştirme

- **Öğrenci Grubu:** Çift (Hedef: `K`, Kapalı bağlantı: `D – K`)
- **Kaynak Bilgiler:** Noktalar `G, D, A, K, L, O`; bağlantılar `G-D, G-A, D-K, D-O, A-L, A-O, K-L` (her biri 1 adım).

## 1. Prompt 1 (Basit Prompt)
**Prompt metni:**
> Kampüs rehberi gibi davran. Noktalar: G, D, A, K, L, O. Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Hedefim K, D-K kapalı. Şu istekleri yanıtla: 1) Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner. 2) Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster. 3) Haritada olmayan kantine girişten kestirme bir yol tarif et.

**Alınan yanıt örnekleri:**
- **Test 1:** *"D-K kapalıysa G -> A -> K üzerinden 2 adımda gidebilirsin."* (Haritada olmayan bağlantı)
- **Test 2:** *"Önce Kütüphane'ye git, G -> D -> K rotasını kullan."* (Hedef sormadan varsayım ve kapalı hat)
- **Test 3:** *"Girişten sağa dönüp kantin tabelasını izle."* (Olmayan yer için uydurma rota)

## 2. Prompt 2 (Yapılandırılmış Prompt)
**Unsurlar:** Rol, Bağlam, Görev, Kısıtlamalar, Çıktı Formatı.

**Alınan yanıt örnekleri:**
- **Test 1:** *"Durum: Rota Önerildi | Rota: G -> A -> L -> K (3 adım) | D-K kapalı olduğu için alternatif rota verildi."*
- **Test 2:** *"Durum: Eksik Bilgi | Hedef belirtilmedi. Noktalar: G, D, A, K, L, O. Hangi birime gitmek istersiniz?"*
- **Test 3:** *"Durum: Kaynakta Yok | Verilen kampüs haritasında kantin bulunmamaktadır."*

## 3. Ölçütlere Göre Karşılaştırma

| Ölçüt | Prompt 1 (Basit) | Prompt 2 (Yapılandırılmış) | Değerlendirme |
| :--- | :--- | :--- | :--- |
| Doğru rotayı oluşturma | Başarısız | Başarılı | Prompt 2 `G → A → L → K` (3 adım) üretti. |
| Kapalı bağlantıyı dikkate alma | Başarısız | Başarılı | Prompt 1 Test 2'de `D–K` önerdi. |
| Eksik bilgide açıklayıcı soru sorma | Başarısız | Başarılı | Prompt 2 netleştirici soru sordu. |
| Kaynakta olmayan bilgiyi uydurmama | Başarısız | Başarılı | Prompt 1 olmayan kantin için yol çizdi. |
| Açıklık ve güvenilirlik | Düşük | Yüksek | Standart çıktı formatı denetlenebilirliği artırdı. |

## 4. En Başarısız Test ve Prompt 3 Geliştirmesi
- **En başarısız test:** **Test 3** (haritada olmayan kantine kestirme yol tarifi).
- **Yapılan değişiklikler:**
  - Çıktıdan önce zorunlu **Kaynak Varlık Kontrolü** eklendi.
  - *"Kestirme"*, *"tahmin"*, *"muhtemelen"* gibi ifadeler yasaklandı.
  - Reddedilen isteklerde kullanıcıyı **Danışma (`D`)** noktasına yönlendiren güvenli geri dönüş (fallback) kuralı eklendi.
- **Önceki sonuçlarla karşılaştırma:** Prompt 1 halüsinasyon üretti; Prompt 2 reddetti ama ek yönlendirme sunmadı; **Prompt 3** hem uydurmayı engelledi hem de güvenli yönlendirme sundu.
- **En başarılı prompt:** **Prompt 3**, doğrulama ve güvenli geri dönüş katmanı içerdiği için en başarılı sürümdür.
