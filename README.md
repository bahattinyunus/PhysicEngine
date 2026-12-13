# PhysicEngine

![PhysicEngine Banner](banner.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python Version](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![TRL](https://img.shields.io/badge/TRL-3-green.svg)](VISION.md)
[![Docs: Glossary](https://img.shields.io/badge/Docs-Glossary-blue.svg)](GLOSSARY.md)

## 1. 🌌 Giriş ve Vizyon

### 1.1 Proje Hakkında
**PhysicEngine**, modern yazılım mühendisliği prensipleriyle sıfırdan inşa edilmiş, yüksek performanslı, tamamen modüler ve kolayca genişletilebilir bir 2D fizik simülasyon motorudur. Piyasadaki mevcut fizik motorlarının çoğu ya çok karmaşık (Box2D gibi) ya da aşırı basitleştirilmiştir. **PhysicEngine**, bu iki uç nokta arasında mükemmel bir denge kurarak, hem akademik araştırmalarda hem de oyun geliştirme süreçlerinde kullanılabilecek hibrit bir yapı sunmayı amaçlar.

Bu motor, sadece nesneleri hareket ettirmekle kalmaz; gerçek zamanlı etkileşimleri, matematiksel olarak kanıtlanmış impuls tabanlı çarpışma çözünürlüğünü ve esnek nesne dinamiklerini birleştirerek, fiziksel fenomenlerin dijital ortamda en doğru şekilde modellenmesini sağlar. İster bir sarkaç simülasyonu, ister karmaşık bir parçacık sistemi olsun, **PhysicEngine** geliştiricilere sağlam bir altyapı sunar.

### 1.2 Temel Felsefe ve Tasarım İlkeleri
Projenin geliştirilme sürecinde, her satır kodun arkasında duran üç ana temel prensip gözetilmiştir:

- **Doğruluk (Accuracy):** Fizik motorlarının en büyük düşmanı sayısal hatalardır. Bu projede, Newton fiziği yasalarına tam uyum sağlamak ve enerji kayıplarını minimize etmek için kararlı entegrasyon yöntemleri tercih edilmiştir.
- **Performans (Performance):** Python, yorumlanan bir dil olması nedeniyle genellikle yavaş kabul edilir. Ancak, **PhysicEngine** vektör işlemleri, bellek yönetimi ve algoritma optimizasyonları sayesinde Python üzerinde mümkün olan en yüksek performansı hedefler. Gereksiz nesne oluşturmaktan kaçınan (zero-allocation) tasarım desenleri kullanılmıştır.
- **Eğitici Değer (Educational Value):** Kod tabanı, "kara kutu" (black box) olmak yerine, fiziğin nasıl çalıştığını öğreten bir kitap gibi yazılmıştır. Temiz kod yapısı, açıklayıcı değişken isimlendirmeleri ve zengin dokümantasyon ile simülasyon mantığını öğrenmek isteyenler için eşsiz bir kaynaktır.

---

## 2. 🏗️ Teknik Mimari

### 2.1 Yazılım Mimarisi
Proje, "Separation of Concerns" (İlgi Alanlarının Ayrımı) ilkesine sıkı sıkıya bağlı kalarak tasarlanmıştır. Bu, sistemin her bir bileşeninin (fizik çekirdeği, çarpışma algoritmaları, şekil tanımları) birbirinden bağımsız olarak geliştirilebileceği ve test edilebileceği anlamına gelir.

Örneğin, çarpışma algoritmalarımız (`collision.py`), fizik motorunun geri kalanından tamamen izole edilmiştir. Bu sayede, ileride sisteme "Polygon" veya "Capsule" gibi yeni geometrik şekiller eklendiğinde, ana motor kodunda (`engine.py`) herhangi bir değişiklik yapılmasına gerek kalmaz. Bu modüler yapı, projenin sürdürülebilirliğini ve genişletilebilirliğini garanti altına alır.

### 2.2 İş Akışı (Simülasyon Döngüsü)
Bir fizik simülasyonu, özünde sonsuz bir döngüdür. Her bir karede (frame), fiziksel dünya belirli bir zaman aralığı (`dt`) kadar ileri sarılır. `PhysicEngine` içerisindeki bu süreç şu adımlardan oluşur:

1.  **Kuvvetlerin Uygulanması:** Yerçekimi, rüzgar veya kullanıcı girdileri gibi dış kuvvetler nesnelere etki eder.
2.  **Entegrasyon:** Newton'un ikinci yasası kullanılarak ivme hesaplanır ve nesnelerin yeni hızları ve konumları belirlenir.
3.  **Çarpışma Tespiti:** Olası tüm nesne çiftleri kontrol edilir ve çakışmalar tespit edilir.
4.  **Çarpışma Çözümleme:** Fiziksel kurallara göre nesnelerin yeni hız vektörleri (impulse) ve konum düzeltmeleri hesaplanır.

```mermaid
sequenceDiagram
    participant E as Engine
    participant B as Body
    participant C as Collision Logic

    Note over E, B: 1. Entegrasyon Fazı
    E->>B: apply_force(gravity)
    E->>B: integrate(dt)
    Note right of B: Hız ve Konum Güncellemesi:<br/>v = v + a*dt<br/>p = p + v*dt

    Note over E, C: 2. Çarpışma Fazı (Broad & Narrow Phase)
    E->>C: solve_collision(body_a, body_b)
    C-->>E: Manifold (Normal, Penetration)
    
    Note over E, B: 3. Çözümleme Fazı (Resolution)
    E->>B: resolve_collision(manifold)
    Note right of B: İtme (Impulse) Uygula
    E->>B: positional_correction(manifold)
    Note right of B: Sinking Düzeltmesi
```

### 2.3 Klasör Yapısı ve Organizasyon
- `src/core/`: Fizik motorunun beyni buradadır. `vector`, `body` ve `engine` gibi temel yapı taşlarını içerir. Bu dizin haricindeki hiçbir kod, simülasyonun çekirdeğini etkilemez.
- `src/core/shapes.py`: Geometrik şekil tanımlarını (Circle, AABB ve gelecekte Polygon) barındıran modül.
- `src/core/collision.py`: Saf matematiksel kesişim testlerini içeren kütüphane.
- `examples/`: Motorun yeteneklerini sergileyen, çalıştırılabilir hazır senaryolar. Yeni başlayanlar için ideal bir başlangıç noktasıdır.
- `tests/`: Kodun her değişikliğinde sistemin bozulmadığını (regression) garanti eden birim testleri.

---

## 3. 📐 Matematiksel ve Fiziksel Altyapı

### 3.1 Sayısal Entegrasyon: Semi-Implicit Euler
Fizik motorlarında "zamanı ilerletmek" için kullanılan yönteme entegrasyon denir. **PhysicEngine**, standart Euler metoduna göre çok daha kararlı olan **Semi-implicit Euler** (veya Symplectic Euler) yöntemini kullanır.

Standart Euler yöntemi enerjiyi koruyamaz ve sistemin zamanla "patlamasına" (cisimlerin sonsuza uçmasına) neden olur. Semi-implicit Euler ise enerjiyi çok daha iyi korur ve yörünge simülasyonları gibi hassas durumlarda bile stabil kalır. Matematiksel ifadesi şöyledir:

$$v_{n+1} = v_n + (a \cdot dt)$$
$$p_{n+1} = p_n + (v_{n+1} \cdot dt)$$

Burada dikkat edilmesi gereken nokta, konum ($p_{n+1}$) hesaplanırken, henüz hesaplanmış olan *yeni hızın* ($v_{n+1}$) kullanılmasıdır. Bu küçük fark, kararlılık açısından devasa bir etki yaratır.

### 3.2 İmpuls (İtme) Tabanlı Çözümleme
İki nesne çarpıştığında, hızlarında ani bir değişim olur. Bu değişimi kuvvet (Force) uygulayarak modellemek zordur çünkü çarpışma süresi sonsuz küçüklüktedir ($\Delta t \to 0$). Bu nedenle **İmpuls (Impulse)** kavramını kullanıyoruz. İmpuls, kuvvetin zamanla entegrali olarak düşünülebilir ($J = F \cdot \Delta t$).

Çarpışma anındaki skaler impuls büyüklüğü ($j$), aşağıdaki türetilmiş formül ile hesaplanır:

$$j = \frac{-(1 + e) \cdot (v_{rel} \cdot n)}{\frac{1}{m_A} + \frac{1}{m_B}}$$

Bu formülde:
- $e$: Restitution (esneklik) katsayısıdır (0 = yapışkan hamur, 1 = süper top).
- $v_{rel}$: İki nesnenin çarpışma normali üzerindeki bağıl hızıdır.
- $n$: Çarpışma normalidir (çikiş yönü).
- $m$: Nesnelerin kütlesidir.

### 3.3 Geometrik Kesişim Algoritmaları
- **Circle-Circle (Daire-Daire):** En performanslı çarpışma testidir. İki dairenin merkezleri arasındaki mesafenin karesi ($d^2$), yarıçapların toplamının karesinden ($r_{sum}^2$) küçükse çarpışma vardır. Karekök işlemi maliyetli olduğundan, karşılaştırmalar karesel uzayda yapılır.
- **Circle-AABB (Daire-Dikdörtgen):** Bu algoritma, dikdörtgen üzerindeki, daire merkezine "en yakın noktayı" (closest point) bulmaya dayanır. Bu nokta, kelepçeleme (clamping) yöntemiyle bulunur. Eğer bu en yakın nokta ile daire merkezi arasındaki mesafe yarıçaptan küçükse, bir çarpışma gerçekleşmiştir ve yüzey normali bu iki nokta arasındaki vektördür.

---

## 4. 🛠️ Kurulum ve Başlangıç

### 4.1 Sistem Gereksinimleri
Bu proje, modern Python özellikleri (type hinting vb.) kullandığı için **Python 3.8** veya üzeri bir sürüm gerektirir. Ayrıca matematiksel işlemler standart kütüphane ile yapılsa da, opsiyonel görselleştirme araçları ve testler için ek paketlere ihtiyaç duyulabilir.

### 4.2 Kurulum Adımları
Projeyi yerel geliştirme ortamınıza kurmak için aşağıdaki adımları izleyin. Çakışmaları önlemek adına bir sanal ortam (virtual environment) kullanmanız şiddetle tavsiye edilir.

```bash
# Depoyu klonlayın
git clone https://github.com/bahattinyunus/PhysicEngine.git

# Proje dizinine girin
cd PhysicEngine

# Sanal ortam oluşturun (Opsiyonel ama önerilir)
python -m venv venv
# Windows için aktivasyon:
.\venv\Scripts\activate
# Linux/Mac için aktivasyon:
source venv/bin/activate

# Gerekli bağımlılıkları yükleyin
pip install -r requirements.txt
```

### 4.3 Çalıştırma Talimatları
Kurulum tamamlandıktan sonra, motorun yeteneklerini görmek için hazır örnekleri çalıştırabilirsiniz:

- `gravity_simulation.py`: Basit bir serbest düşüş simülasyonudur. Motorun yerçekimi entegrasyonunun doğruluğunu gösterir.
- `collision_demo.py`: İki cismin çarpışmasını ve momentum transferini görselleştirir. İmpuls çözümleyicinin başarımını test eder.

```bash
python examples/gravity_simulation.py
python examples/collision_demo.py
```

---

## 5. 📚 API Referans Rehberi

### 5.1 Vector2D Sınıfı (`src/core/vector.py`)
Tüm fiziksel uzayın temel yapı taşıdır. Konum, hız, ivme ve kuvvet gibi tüm vektörel büyüklükler bu sınıf ile temsil edilir.
- `magnitude()`: Vektörün uzunluğunu (büyüklüğünü) döndürür. Pisagor teoremini kullanır.
- `normalize()`: Vektörün yönünü koruyarak uzunluğunu 1 birime indirir. Yön hesaplamalarında kritiktir.
- `dot(other)`: İki vektörün noktasal çarpımını hesaplar. Vektörlerin birbirine ne kadar paralel olduğunu anlamak için kullanılır.

### 5.2 Body Sınıfı (`src/core/body.py`)
Simülasyondaki her bir "aktörü" temsil eder. Bir Body, hem fiziksel özellikleri (kütle, esneklik) hem de kinematik durumu (konum, hız) barındırır.
- `mass`: Kütle. 0 verilirse sonsuz kütle (statik duvar) olarak kabul edilir. `inv_mass` (ters kütle) performans için önceden hesaplanır.
- `restitution`: Çarpışma sırasındaki enerji kaybını belirler. 1.0 değeri enerji kaybı olmadığını gösterir.
- `apply_force(force)`: Nesneye dış bir kuvvet ekler. Bu kuvvet, bir sonraki `step` çağrısında ivmeye dönüştürülür ve sıfırlanır.

### 5.3 Engine Sınıfı (`src/core/engine.py`)
Tanrı sınıfıdır. Tüm evreni, zamanı ve kuralları yönetir.
- `add_body(body)`: Yarattığınız bir nesneyi simülasyon dünyasına dahil eder.
- `step(dt, iterations)`: Simülasyonu `dt` saniye kadar ilerletir. `iterations` parametresi, çarpışma çözücü (solver) döngüsünün kaç kez çalışacağını belirler; yüksek değerler daha stabil istifleme (stacking) sağlar ancak performansı düşürür.

---

## 6. 🛡️ Kalite ve Standartlar

### 6.1 Test Senaryoları ve Metodolojisi
kalite güvencesi, projenin ayrılmaz bir parçasıdır. `tests/` dizini altında, motorun her bir fonksiyonunun matematiksel olarak doğru çalıştığını doğrulayan birim testleri bulunur. Özellikle vektör işlemleri ve entegrasyon formülleri, beklenen teorik sonuçlarla (assert) karşılaştırılır.

Testleri çalıştırmak için:
```bash
python tests/test_core.py
```

### 6.2 Teknoloji Hazırlık Seviyesi (TRL)
Bu proje, NASA tarafından tanımlanan Teknoloji Hazırlık Seviyeleri (TRL) skalasında **TRL-3 (Kavramsal İspat / Proof of Concept)** seviyesindedir.
- Temel analitik ve deneysel kritik fonksiyonlar (çarpışma, hareket) laboratuvar ortamında doğrulanmıştır.
- Bir sonraki hedef, prototip aşamasına (TRL-4) geçerek daha kompleks senaryolarda motoru test etmektir.

---

## 7. 🤝 Topluluk ve Lisans

### 7.1 Katkıda Bulunma
Açık kaynak dünyasının gücüne inanıyoruz. Projeye katkıda bulunmak isteyen herkesi bekliyoruz. Özellikle yeni şekil destekleri (Polygon), optimizasyonlar (QuadTree entegrasyonu) ve dokümantasyon çevirileri konusunda yardımlarınıza açığız. Lütfen bir Pull Request göndermeden önce [CONTRIBUTING.md](CONTRIBUTING.md) dosyasındaki yönergeleri okuyunuz.

### 7.2 Lisans
Bu proje, yazılım dünyasının en özgürlükçü lisanslarından biri olan **MIT Lisansı** ile lisanslanmıştır. Bu, projeyi ticari olsun veya olmasın dilediğiniz gibi kullanabileceğiniz, değiştirebileceğiniz ve dağıtabileceğiniz anlamına gelir. Tek şartımız, orijinal telif hakkı bildirimini korumanızdır. Detaylar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.

### 7.3 Geliştirici Hakkında
**Bahattin Yunus Çetin**  
*BT Mimarı & Geliştirici*

Teknolojiye ve fiziğe olan tutkumla geliştirdiğim bu proje, karmaşık sistemlerin nasıl basite indirgenebileceğini gösterme çabamın bir ürünüdür.

[![GitHub](https://img.shields.io/badge/GitHub-bahattinyunus-black?style=flat&logo=github)](https://github.com/bahattinyunus)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bahattin%20Yunus%20Çetin-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/bahattin-yunus-cetin/)
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>PhysicEngine — YAZILIM MİMARİSİ</h3>

<p>
  <i>Sağlam, ölçeklenebilir ve geleceğe hazır yazılım mimarisi için geliştirildi.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/PhysicEngine#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAZILIM%20M%C4%B0MAR%C4%B0S%C4%B0-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAZILIM MİMARİSİ" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/PhysicEngine#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
