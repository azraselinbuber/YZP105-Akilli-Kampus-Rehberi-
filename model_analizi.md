# Görev 2: Tabela Tanıma Modeli Performans ve Güvenilirlik Analizi

**Öğrenci Grubu:** Çift (Öğrenci numarasının son rakamı çift)  
**Hedef Sınıf:** Kütüphane (`K`)  
**Kapalı Bağlantı (Senaryo Bağlamı):** Danışma – Kütüphane (`D – K`)  
**Güven Kontrol Eşiği:** %80 (≥ %80 otomatik kabul, < %80 insan kontrolü)

---

## 1. Test Sonuçlarının Doğru ve Yanlış Olarak Sınıflandırılması

Verilen 6 yön tabelası test örneği gerçek sınıf, model tahmini ve güven skoruna göre incelenmiştir:

| Örnek | Gerçek Sınıf | Tahmin | Güven Skoru | Sonuç | Hedef Sınıf (`K`) Karışıklık Matrisi Etiketi |
| :---: | :---: | :---: | :---: | :---: | :--- |
| Örnek 1 | K | K | %93 | **Doğru** | True Positive (TP) |
| Örnek 2 | L | K | %84 | **Yanlış** | False Positive (FP) |
| Örnek 3 | O | O | %92 | **Doğru** | True Negative (TN) |
| Örnek 4 | K | L | %55 | **Yanlış** | False Negative (FN) |
| Örnek 5 | L | L | %95 | **Doğru** | True Negative (TN) |
| Örnek 6 | O | K | %52 | **Yanlış** | False Positive (FP) |

* **Doğru Tahminler (3/6):** Örnek 1, Örnek 3, Örnek 5
* **Yanlış Tahminler (3/6):** Örnek 2, Örnek 4, Örnek 6

---

## 2. Doğruluk Oranı (Accuracy) Hesabı

Doğruluk oranı, toplam test örnekleri içinde modelin doğru sınıflandırdığı örneklerin oranını gösterir:

$$\text{Accuracy} = \frac{\text{Doğru Tahmin Sayısı}}{\text{Toplam Örnek Sayısı}}$$

$$\text{Accuracy} = \frac{3}{6} = 0{,}50 = \%50$$

**Değerlendirme:** Model test setindeki 6 tabelanın yarısını yanlış tanımıştır. Kampüs içinde ziyaretçileri yönlendiren bir sistem için %50 doğruluk kabul edilebilir değildir; ek doğrulama katmanı ve veri iyileştirmesi gerekir.

---

## 3. Hedef Sınıf (`K` – Kütüphane) İçin Precision Hesabı

**Precision (Kesinlik)**, modelin `K` (Kütüphane) tahmini yaptığı örneklerin gerçekten kaç tanesinin `K` olduğunu ölçer:

$$\text{Precision}_K = \frac{\text{TP}_K}{\text{TP}_K + \text{FP}_K}$$

### Hesaplama Adımları
1. **True Positive ($\text{TP}_K$):** Gerçekte `K` olup modelin de `K` tahmin ettiği örnekler:
   * Örnek 1 (Gerçek: `K`, Tahmin: `K`, Güven: %93) → **$\text{TP}_K = 1$**
2. **False Positive ($\text{FP}_K$):** Gerçekte `K` olmadığı hâlde modelin yanlışlıkla `K` tahmin ettiği örnekler:
   * Örnek 2 (Gerçek: `L`, Tahmin: `K`, Güven: %84)
   * Örnek 6 (Gerçek: `O`, Tahmin: `K`, Güven: %52)
   * Toplam → **$\text{FP}_K = 2$**
3. **Formül uygulaması:**
   $$\text{Precision}_K = \frac{1}{1 + 2} = \frac{1}{3} \approx 0{,}3333 = \%33{,}3$$

**Yorum:** Modelin "burası Kütüphane (`K`)" dediği 3 durumun yalnızca 1'i doğrudur. Özellikle Örnek 2'de yüksek güvenle (%84) yapılan yanlış `K` tahmini, kullanıcıyı doğrudan yanlış yöne sevk etme riski taşır.

---

## 4. %80 Güven Eşiği ve İnsan Kontrolüne Gönderilecek Örnekler

Kurala göre güven skoru **%80 ve üzerinde** olan tahminler otomatik kabul edilir; **%80'in altındaki** tahminler insan kontrolüne (Human-in-the-Loop) gönderilir.

* **Otomatik Kabul Edilen Örnekler (≥ %80):**
  * **Örnek 1** (`K → K`, %93) — Doğru
  * **Örnek 2** (`L → K`, %84) — **Yanlış (kritik sessiz hata)**
  * **Örnek 3** (`O → O`, %92) — Doğru
  * **Örnek 5** (`L → L`, %95) — Doğru
* **İnsan Kontrolüne Gönderilecek Örnekler (< %80):**
  * **Örnek 4** (Gerçek: `K`, Tahmin: `L`, Güven: **%55**)
  * **Örnek 6** (Gerçek: `O`, Tahmin: `K`, Güven: **%52**)

**Dikkat Çeken Bulgular:**
* Eşik mekanizması belirsiz iki hatayı (Örnek 4 ve Örnek 6) yakalayarak insan incelemesine taşır.
* Ancak **Örnek 2 (%84)** eşik değerinin üzerinde kaldığı için tek başına güven eşiğine dayanmak, yüksek güvenli hataları engellemeye yetmez.

---

## 5. Yüksek Güven Skorlu Yanlış Tahmin ve Nedenleri

* **İlgili Örnek:** **Örnek 2** — Gerçek sınıf: `L` (Laboratuvar), Tahmin: `K` (Kütüphane), Güven skoru: **%84**.

### Yüksek Güven Skoru Neden Her Zaman Doğru Sonuç Anlamına Gelmez?
1. **Aşırı Güven ve Kalibrasyon Eksikliği:** Sınıflandırma modellerinin son katmanındaki olasılık çıktıları (örneğin softmax), modelin gerçek doğruluk olasılığıyla birebir örtüşmeyebilir. Model, yanlış bir sınıfa da yüksek puan verebilir.
2. **Görsel ve Yapısal Benzerlik:** Kampüs tabelalarında ortak yazı tipi, renk paleti, çerçeve veya yön okları bulunabilir. Kısmi kapanma, parlama veya kamera açısı bozulması `L` ve `K` tabelalarını birbirine yaklaştırabilir.
3. **Dağılım Kayması ve Eğitim Verisi Yanlılığı:** Eğitim setindeki ışık/mesafe koşulları test anındaki koşullardan farklıysa veya `K` sınıfı veri setinde daha baskınsa, model belirsiz görüntüyü tanıdığı en yakın sınıfa yüksek güvenle atayabilir.
4. **Bağlam Eksikliği:** Tek bir karedeki tabela görüntüsü, binanın veya koridorun önceki adımlarla uyumlu olup olmadığını kontrol etmez; bu nedenle rota mantığıyla çelişen yüksek güvenli tahminler ortaya çıkabilir.

---

## 6. Özet Karar Notu

* Bu modelin mevcut haliyle **tek başına** yönlendirme kararını vermesi önerilmez.
* Eşik altı örnekler (Örnek 4 ve Örnek 6) insan kontrolüne yönlendirilmeli; yüksek güvenli ama rota/bağlamla çelişen durumlar (Örnek 2 gibi) için ek doğrulama (ikinci kare, QR/NFC veya kampüs haritası tutarlılık kontrolü) eklenmelidir.
