# İmamoğlufication

Yüklenen fotoğrafın piksellerinin yerlerini değiştirerek İmamoğlu portresine benzeten statik site. Her şey tarayıcıda çalışır.

- Fotoğrafta yüz varsa MediaPipe yüz algılayıcısıyla bulunur; fotoğraf, gözleri, burnu ve ağzı İmamoğlu'nunkilerin üstüne gelecek şekilde kaydırılır, ölçeklenir ve döndürülür. Böylece iki yüz birbirine karışır.
- Her piksel bir parçacıktır. Rastgele piksel takasları maliyeti (renk farkı, ağırlıklı olarak parlaklık + orijinal yerden uzaklık) azalttığı sürece tutulur; bu canlı olarak her karede yapılır.
- Parçacıklar yeni yerlerine yay fiziğiyle akar, görüntü Voronoi hücreleri olarak çizilir (jump flooding), böylece hareket sırasında boşluk kalmaz.
- "Orijinalden iz" kaydırıcısı piksellerin ne kadar yerinde kalmak istediğini belirler (0: tam İmamoğlu, 100: neredeyse orijinal); dönüşüm sırasında da değiştirilebilir.
- Çizim modunda sonuç ekranına çizilen şekil yeni hedef olur ve pikseller ona akar.

Çalıştırmak için: `python3 -m http.server` ve http://localhost:8000 adresini aç.

`vendor/mediapipe` (@mediapipe/tasks-vision 1.4.0) ve `models/blaze_face_short_range.tflite` Google'ın Apache 2.0 lisanslı dosyalarıdır (bkz. `vendor/mediapipe/LICENSE`).
