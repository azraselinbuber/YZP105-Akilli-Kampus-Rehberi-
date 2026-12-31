Görev 1 – Rota bulma ve karar kuralları
1. Kampüs haritası
Kampüsteki noktalar:

G: Giriş

D: Danışma

A: Asansör

K: Kütüphane

L: Laboratuvar

O: Öğrenci İşleri

Bağlantılar çift yönlüdür ve her bağlantının maliyeti 1 adımdır.

Kampüs bağlantı şeması

Disruping Drug Cartels Using Graph Theory | CyberMouse
 
Aşağıdaki rotalar verilen bağlantı listesine göre hesaplanmıştır; görsel yalnızca şematik anlatım içindir.

G – D

G – A

D – K

D – O

A – L

A – O

K – L

2. Tüm bağlantılar açıkken en kısa rotalar
Çift grup – Hedef Kütüphane (K)

G → D → K

Adım 1: Giriş – Danışma

Adım 2: Danışma – Kütüphane

Toplam maliyet: 2 adım.

Tek grup – Hedef Laboratuvar (L)

G → A → L

Adım 1: Giriş – Asansör

Adım 2: Asansör – Laboratuvar

Toplam maliyet: 2 adım.

3. Kapalı bağlantı varken alternatif rotalar
Çift grup: D – K bağlantısı kapalı

Normalde kullanılan G → D → K rotası artık geçerli değildir.

Alternatif rota:

Giriş
Asansör
Laboratuvar
Kütüphane
G → A → L → K
Toplam: 3 adım

Tek grup: A – L bağlantısı kapalı

Normalde kullanılan G → A → L rotası artık geçerli değildir.

Alternatif rota:

Giriş
Danışma
Kütüphane
Laboratuvar
G → D → K → L
Toplam: 3 adım

4. Rota sonuçlarının karşılaştırılması
Senaryo

Normal rota

Alternatif rota

Çift – K

2 adım

3 adım

Tek – L

2 adım

3 adım

5. BFS ve DFS algoritmalarının karşılaştırılması
BFS (Breadth-First Search):

Önce başlangıç noktasına yakın düğümleri ziyaret eder.

Katman katman ilerler.

Ağırlıksız grafiklerde en kısa yolu bulmayı garanti eder.

Bu problemde her bağlantı 1 adım olduğu için uygundur.

DFS (Depth-First Search):

Bir yönde mümkün olduğunca derine ilerler.

Çıkmazla karşılaşırsa geri döner.

En kısa yolu bulmayı garanti etmez.

Daha uzun bir rota bulabilir.

Sonuç: Bu problem için BFS algoritması daha uygundur. Çünkü amaç, kapalı bağlantıları dikkate alarak girişten hedefe en az adımla ulaşmaktır. BFS, ağırlıksız grafiklerde en kısa yolu garanti eder.

6. IF–THEN karar kuralları
Kural 1 – Bağlantının kapalı olması

IF kullanıcının gitmek istediği rota üzerinde kapalı bir bağlantı varsa,

THEN kapalı bağlantı kullanılmamalı, mevcut bağlantılar üzerinden alternatif en kısa rota hesaplanmalıdır.

Örnek: Çift gruptaki bir kullanıcı Kütüphaneye gitmek istediğinde D–K bağlantısı kapalıysa sistem G → A → L → K rotasını önerir.

Kural 2 – Hedef bilgisinin belirtilmemesi

IF kullanıcı hedef noktasını belirtmemişse,

THEN sistem rastgele rota oluşturmamalı ve kullanıcıya gitmek istediği yeri sormalıdır.

Örnek:

Kullanıcı: "Bir yere gitmek istiyorum."

Asistan: "Size yardımcı olabilmem için hangi noktaya gitmek istediğinizi belirtir misiniz? Kütüphane, Laboratuvar, Öğrenci İşleri veya başka bir kampüs noktası olabilir."

