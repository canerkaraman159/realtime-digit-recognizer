MNIST veri seti ile eğittiğim Evrişimli Sinir Ağı (CNN) modelini kullanarak bilgisayar kamerasından gerçek zamanlı el yazısı rakam tanıma yaptığım derin öğrenme projesi.

### Neler Öğrendim ve Yaptım?

* İlk olarak orijinal MNIST veri setinin siyah arka plan üzerine beyaz yazılardan oluştuğu ve bende kağıda siyah kalemle yazıp kameraya göstereceğim için eğitim verilerinin renklerini ters çevirerek (beyaz zemin üzerine siyah rakam) kodumu buna uyumlu hale getirdim.
* Kameraya kağıdı tutarken oluşabilecek açı, mesafe ve hizalama farklarında modelin yanılmaması için veri artırma (data augmentation) teknikleriyle görsellere hafif döndürme, kaydırma ve yakınlaştırma uyguladım.
* Görüntülerdeki çizgi ve kıvrım özelliklerini yakalayabilmek için iki katmanlı bir Evrişimli Sinir Ağı (CNN) kurup 10 epoch boyunca eğittim ve modeli kaydettim.
* OpenCV ile canlı kamera akışı açıp ekranın ortasına bir odak alanı (ROI) yerleştirdim yalnızca bu kutu içindeki görüntüyü kırpıp gri tonlamaya çevirerek ve modelin beklediği `28x28` boyutuna ölçekleyerek anlık rakam tahminlerini ekrana yazdırtdım.

### Örnek Çıktılar

<img width="839" height="398" alt="tahmın4" src="https://github.com/user-attachments/assets/05d3c2fb-5108-4dea-b546-17951621e0d0" />
<img width="763" height="408" alt="tahmın6" src="https://github.com/user-attachments/assets/535d1b38-ec7f-4f02-8714-a0b69a4464bf" />




### Kullanılan Araçlar

Python, TensorFlow / Keras, OpenCV, NumPy, Matplotlib
