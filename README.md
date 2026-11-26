MNIST veri seti ile eğittiğim Evrişimli Sinir Ağı (CNN) modelini kullanarak bilgisayar kamerasından gerçek zamanlı el yazısı rakam tanıma yaptığım derin öğrenme projesi.

### Neler Öğrendim ve Yaptım?

* İlk olarak orijinal MNIST veri setinin siyah arka plan üzerine beyaz yazılardan oluştuğu ve bende kağıda siyah kalemle yazıp kameraya göstereceğim için eğitim verilerinin renklerini ters çevirerek (beyaz zemin üzerine siyah rakam) kodumu buna uyumlu hale getirdim.
* Kameraya kağıdı tutarken oluşabilecek açı, mesafe ve hizalama farklarında modelin yanılmaması için veri artırma (data augmentation) teknikleriyle görsellere hafif döndürme, kaydırma ve yakınlaştırma uyguladım.
* Görüntülerdeki çizgi ve kıvrım özelliklerini yakalayabilmek için iki katmanlı bir Evrişimli Sinir Ağı (CNN) kurup 10 epoch boyunca eğittim ve modeli kaydettim.
* OpenCV ile canlı kamera akışı açıp ekranın ortasına bir odak alanı (ROI) yerleştirdim yalnızca bu kutu içindeki görüntüyü kırpıp gri tonlamaya çevirerek ve modelin beklediği `28x28` boyutuna ölçekleyerek anlık rakam tahminlerini ekrana yazdırtdım.

### Örnek Çıktılar

| Rakam 4 Tahmini | Rakam 6 Tahmini |
| :---: | :---: |
| ![Tahmin 4](Ekran%20görüntüsü%202026-09-15%20185722.png) | ![Tahmin 6](Ekran%20görüntüsü%202026-09-15%20185734.png) |

### Kullanılan Araçlar

Python, TensorFlow / Keras, OpenCV, NumPy, Matplotlib
