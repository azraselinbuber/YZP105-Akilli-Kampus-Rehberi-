# Görev 1: Kampüs Haritası, Rota Planlama ve Karar Kuralları

**Öğrenci Grubu:** Çift (Öğrenci numarasının son rakamı çift)  
**Başlangıç Noktası:** Giriş (`G`)  
**Hedef Nokta:** Kütüphane (`K`)  
**Kapalı Bağlantı:** Danışma – Kütüphane (`D – K`)

---

## 1. Tüm Bağlantılar Açıkken En Kısa Rota

Kampüsteki çift yönlü bağlantılar (her birinin maliyeti 1 adım):
* `G – D`, `G – A`
* `D – K`, `D – O`
* `A – L`, `A – O`
* `K – L`

Başlangıç noktası `G` ile hedef `K` arasındaki tüm olası basit yollar incelendiğinde:
* `G → D → K`: **2 adım**
* `G → A → L → K`: **3 adım**
* `G → D → O → A → L → K`: **5 adım**
* `G → A → O → D → K`: **4 adım**

**Sonuç:**  
Tüm bağlantılar açıkken en kısa rota **`G → D → K`** (Giriş → Danışma → Kütüphane) olup toplam maliyeti **2 adımdır**.

---

## 2. Kapalı Bağlantı (`D – K`) Dikkate Alındığında Alternatif En Kısa Rota

`D – K` bağlantısı kapalı olduğunda Danışma (`D`) üzerinden doğrudan Kütüphane'ye (`K`) geçiş yapılamaz. Kalan bağlantılar üzerinden `G` noktasından `K` noktasına ulaşan yollar:
* `G → A → L → K`: **3 adım**
* `G → D → O → A → L → K`: **5 adım**

**Sonuç:**  
`D – K` bağlantısı kapalıyken alternatif en kısa rota **`G → A → L → K`** (Giriş → Asansör → Laboratuvar → Kütüphane) olup toplam maliyeti **3 adımdır**.

| Durum | En Kısa Rota | Geçilen Noktalar | Adım Sayısı |
| :--- | :--- | :--- | :---: |
| Tüm bağlantılar açık | `G → D → K` | Giriş → Danışma → Kütüphane | 2 |
| `D – K` bağlantısı kapalı | `G → A → L → K` | Giriş → Asansör → Laboratuvar → Kütüphane | 3 |

---

## 3. BFS ve DFS Algoritmalarının Karşılaştırılması

| Kriter | BFS (Genişlik Öncelikli Arama) | DFS (Derinlik Öncelikli Arama) |
| :--- | :--- | :--- |
| **Çalışma Mantığı** | Başlangıç düğümünden başlayarak önce aynı mesafedeki (1. seviye, sonra 2. seviye) tüm komşuları sırayla gezer. | Bir dal boyunca gidebildiği en derin noktaya kadar ilerler, çıkmaza girince geri döner (backtracking). |
| **Veri Yapısı** | Kuyruk (Queue - FIFO: İlk giren ilk çıkar) | Yığın (Stack - LIFO: Son giren ilk çıkar) |
| **En Kısa Yol Garantisi** | **Var** (Tüm kenar ağırlıkları eşit/1 adım olduğunda bulduğu ilk çözüm her zaman en kısa yoldur.) | **Yok** (Önce uzun bir dala sapıp hedefe daha fazla adımda ulaşabilir.) |
| **Bellek Kullanımı** | Geniş graflarda aynı seviyedeki tüm düğümleri kuyrukta tuttuğu için daha fazla bellek tüketir. | Sadece aktif yol üzerindeki düğümleri tuttuğu için genellikle daha az bellek tüketir. |

**Bu Problem İçin En Uygun Algoritma: BFS (Breadth-First Search)**  
**Gerekçesi:**  
Kampüs haritasındaki tüm bağlantıların maliyeti eşittir (her biri **1 adım**). Ağırlıksız (veya eşit ağırlıklı) bir grafta iki düğüm arasındaki **en kısa (en az adımlı) rotayı garanti eden** algoritma BFS'dir.

* **BFS ile çözüm (D – K kapalıyken):** `G` düğümünden 1 adımda `{D, A}` kuyruğa eklenir. Ardından 2 adımda `D`'den `{O}`, `A`'dan `{L, O}` eklenir. 3. adımda `L`'den `K` bulunur ve algoritma en kısa yol olan `G → A → L → K` (3 adım) sonucunu garanti ederek durur.
* **DFS ile risk:** DFS eğer önce `D` yönünü ve ardından `O` yönünü seçerse `G → D → O → A → L → K` şeklinde **5 adımlık** bir yolu ilk çözüm olarak bulabilir; en kısa yolu garanti etmek için tüm grafı taramak zorunda kalır.

---

## 4. IF–THEN Karar Kuralları

### Kural 1: Bağlantının Kapalı Olması Durumu
```text
IF (seçilen_rota üzerindeki bir bağlantı == "KAPALI")
THEN (kapalı bağlantıyı mevcut graftan geçici olarak çıkar)
     AND (BFS algoritmasını kalan aktif bağlantılar üzerinde yeniden çalıştır)
     AND (kullanıcıya hangi bağlantının kapalı olduğunu belirterek alternatif en kısa rotayı sun)
