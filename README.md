# DBSCAN Clustering – Vize Projesi 🎓

Bu proje, **Yapay Zeka Mühendisliği Yüksek Lisans** dersi kapsamında hazırlanan  
**“DBSCAN Clustering (Density-Based Spatial Clustering of Applications with Noise)”** sunumunu ve örnek kodları içerir.

---

## 📂 Proje Dosyaları

- **`DBSCAN Clustering.pptx`**
  - Ders için hazırlanan **ana sunum** dosyasıdır.
  - İçerik:
    - Kümelendirme (clustering) kavramı
    - Neden DBSCAN’e ihtiyaç duyulduğu (K-Means’in sınırlamaları)
    - DBSCAN’in mantığı, temel kavramları (ε, MinPts, core/border/noise)
    - Algoritmanın adımları ve akış diyagramı
    - Parametre seçimi (k-distance grafiği)
    - Avantajlar / dezavantajlar
    - Gerçek hayat kullanım alanları
    - K-Means ile karşılaştırma
    - Özet ve kaynaklar

- **`DBSCAN_Concept_Diagrams.ipynb`**
  - DBSCAN kavramlarını desteklemek için hazırlanan **Jupyter Notebook** dosyasıdır.
  - İçerik:
    - Basit 2D nokta bulutları üzerinden eps-komşuluğu ve MinPts gösterimi
    - Core / border / noise noktalarının görselleştirilmesi
    - Parametre değişiminin küme yapısına etkisi
    - Sunumda kullanılan veya benzer olan grafikleri üretmek için örnek kodlar

---

## 🧠 Projenin Amacı

Bu çalışmanın hedefi:

- **Kümelendirme (clustering)** kavramını kısaca tanıtmak,
- **DBSCAN algoritmasının** sezgisel mantığını ve işleyişini açıklamak,
- ε ve MinPts parametrelerinin kümeleri nasıl etkilediğini görselleştirmek,
- DBSCAN’i **K-Means** gibi klasik yöntemlerle karşılaştırmak,
- Gerçek dünyadan **kullanım alanları** (coğrafi veri, anomali tespiti, müşteri segmentasyonu vb.) hakkında fikir vermek,
- Basit kod örnekleriyle algoritmayı uygulamalı olarak göstermek.

---

## ▶️ Nasıl Kullanılır?

### 1. Sunumu İncelemek

1. `DBSCAN Clustering.pptx` dosyasını PowerPoint (veya uyumlu bir ofis programı) ile açın.
2. Slaytlar üzerinden:
   - Teorik kısmı okuyabilir,
   - Eklemek istediğiniz notları veya görselleri düzenleyebilirsiniz.
3. Sunum, derste **anlatım sırası** olacak şekilde tasarlanmıştır.

### 2. Notebook’u Çalıştırmak

1. Gerekli Python paketleri (yüklü değilse):

   ```bash
   pip install jupyter scikit-learn matplotlib numpy
   ```
2. Notebook’u açın:
    ```bash
   jupyter notebook DBSCAN_Concept_Diagrams.ipynb
   ```
3.Hücreleri sırayla çalıştırarak:

- Küçük veri kümeleri,
- eps / MinPts etkisi,
- Core / border / noise noktalarının renklendirilmiş grafikleri

gibi görselleri görebilir ve gerekirse sunuma ekran görüntüsü olarak ekleyebilirsiniz.

---

🔍 Kısa Teorik Özet

**Clustering (Kümelendirme):**  
Etiketli veri olmadan, benzer örnekleri aynı gruba toplayan denetimsiz öğrenme tekniğidir.

**DBSCAN:**

- Yoğunluk tabanlı bir kümeleme algoritmasıdır.
- Kümeleri yoğun bölgeler, gürültüyü ise seyrek bölgeler olarak tanımlar.
- Küme sayısını başta belirtmeyi gerektirmez.
- Keyfi şekilli kümeleri (hilal, halka, spiral vb.) yakalayabilir.
- Aykırı değerleri (outlier) noise olarak doğal biçimde ayırır.

**Temel Parametreler:**

- **ε (eps):** Komşuluk yarıçapı (bir noktanın çevresinde bakılan mesafe).
- **MinPts:** Bir bölgenin yoğun sayılabilmesi için gerekli en az nokta sayısı.

---

📚 Kaynaklar

Sunumda ve notebook’ta yararlanılan temel kaynaklar:

- Ester, M., Kriegel, H.-P., Sander, J., Xu, X. (1996).  
  *A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise.*
- scikit-learn dokümantasyonu – `sklearn.cluster.DBSCAN`
- Çeşitli eğitim siteleri ve blog yazıları (Datacamp, GeeksforGeeks, vb.) – DBSCAN anlatımları, parametre seçimi ve uygulama örnekleri.

---

✉️ Not

Bu çalışma, **Yapay Zeka Mühendisliği Yüksek Lisans** dersi için hazırlanmış bir **vize projesidir**.  
Sunum ve notebook, hem derste sunum yapmak hem de DBSCAN kavramını tekrar çalışmak için kullanılabilir.
