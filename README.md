# İmamoğlufication

Yüklenen fotoğrafın piksellerinin yerlerini değiştirerek İmamoğlu portresine benzeten statik site. Her şey tarayıcıda çalışır.

- Her piksel bir parçacıktır. Rastgele piksel takasları, renk farkını (ve istenirse orijinal yerden uzaklığı) azalttığı sürece tutulur; bu canlı olarak her karede yapılır.
- Parçacıklar yeni yerlerine yay fiziğiyle akar, görüntü Voronoi hücreleri olarak çizilir (jump flooding), böylece hareket sırasında boşluk kalmaz.
- "Orijinalden iz" kaydırıcısı piksellerin ne kadar yerinde kalmak istediğini belirler; dönüşüm sırasında da değiştirilebilir.
- Çizim modunda sonuç ekranına çizilen şekil yeni hedef olur ve pikseller ona akar.

Çalıştırmak için: `python3 -m http.server` ve http://localhost:8000 adresini aç.
