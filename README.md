# İmamoğlufication

Herhangi bir fotoğrafı, piksellerinin yalnızca yerlerini değiştirerek İmamoğlu portresine dönüştüren statik site. Her şey tarayıcıda çalışır.

Algoritma ve animasyon, Spu7Nix'in [obamify](https://github.com/Spu7Nix/obamify) projesinden (MIT, bkz. `licenses/obamify-LICENSE`) JavaScript'e uyarlanmıştır:

- **Eşleştirme** (Web Worker'da): Her piksel önce kendi yerinde durur. Rastgele bir piksel, küçülen bir pencere içindeki başka bir pikselle yer değiştirir; bu takas `renk farkı² × ağırlık + (uzaklık² × yakınlık)²` toplamını azaltıyorsa tutulur. Pencere her turda %1 küçülür.
- **Ağırlık haritası** (`weights.png`): Yüz ve kafa çok önemli, takım elbise orta, arka plan neredeyse önemsiz. Bu yüzden yüz net oluşur, arka planda orijinal fotoğraf kalır.
- **Animasyon:** Her piksel bir hücredir. Hedefine zamanla güçlenen bir kuvvetle çekilir, komşularını iter ve onların hızına uyar. Bu da akışkan, girdaplı hareketi verir. Hücreler Voronoi bölgeleri olarak çizilir (jump flooding).
- **Yüz hizalama:** Fotoğrafta yüz varsa MediaPipe yüz algılayıcısıyla bulunur ve gözler İmamoğlu'nun gözleriyle çakışacak şekilde kırpılır.

Çalıştırmak için: `python3 -m http.server` ve http://localhost:8000 adresini aç.

`vendor/mediapipe` (@mediapipe/tasks-vision 1.4.0) ve `models/blaze_face_short_range.tflite` Google'ın Apache 2.0 lisanslı dosyalarıdır (bkz. `vendor/mediapipe/LICENSE`).
