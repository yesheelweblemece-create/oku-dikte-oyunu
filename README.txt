OKU DİKTE OYUNU – DOSYA PAKETİ

İÇERİK
- index.html: Oyun
- images/1.png: Açılış ekranı
- images/2.png – images/43.png: 42 soru görseli
- audio/oku-1.wav – audio/oku-42.wav: Ses kayıtları

BİLGİSAYARDA TEST
1. ZIP dosyasını bir klasöre çıkarın.
2. index.html dosyasına çift tıklayın.
3. Açılış ekranındaki oynat simgesine tıklayın.
4. Sorular başlayınca kelime sesi otomatik çalar. Ortadaki resme tıklayarak tekrar dinletebilirsiniz.

OYUN KURALLARI
- Doğru cevap 1,5 saniye yeşil görünür ve sonraki soruya otomatik geçilir.
- Yanlış cevap kırmızı yanıp söner ve kısa bir uyarı sesi çalar.
- 42 soru tamamlanınca bitiş ekranı görünür.

BLOGGER'A EKLEME
Blogger yazılarına doğrudan ZIP yüklenerek oyun çalıştırılamaz. Oyun dosyalarının (index.html, images klasörü ve audio klasörü) web üzerinde barındırılması gerekir.
Önerilen yöntem:
1. ZIP'i çıkarın ve içindeki dosyaları bir GitHub deposuna yükleyin.
2. Depoda Settings > Pages bölümünden GitHub Pages'i etkinleştirin. Kaynak olarak ana dalı (main) ve kök klasörü (/) seçin.
3. GitHub Pages size https://KULLANICI.github.io/DEPO/ benzeri bir adres verecektir.
4. Blogger'da ilgili yazıyı açın, HTML görünümüne geçin ve aşağıdaki iframe kodunu ekleyin. SRC bölümünü kendi GitHub Pages adresinizle değiştirin:

<iframe
  src="https://KULLANICI.github.io/DEPO/"
  width="100%"
  height="650"
  style="border:0; max-width:1200px; display:block; margin:auto;"
  allow="autoplay"
  loading="lazy">
</iframe>

Not: Mobil görünümde daha iyi sonuç için Blogger yazı alanının genişliğinin yeterli olduğundan emin olun. Iframe yüksekliğini gerekirse 650 yerine 700 veya 750 yapabilirsiniz.
