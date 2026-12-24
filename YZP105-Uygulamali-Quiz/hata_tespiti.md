# Görev 2 – Yapay Zekânın Hatalarını Bulma

Bu görevde verilen beş ifade, 3–5 veri setindeki sonuçlar kullanılarak değerlendirilmiştir.

## 1. “Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır.”

**Değerlendirme: Yanlış**

Toplam 250 e-postanın tamamı doğru sınıflandırılmamıştır. 35 spam e-posta doğru tespit edilmiş, 170 normal e-posta doğru sınıflandırılmıştır. Ancak 30 normal e-posta yanlışlıkla spam olarak işaretlenmiş ve 15 gerçek spam tespit edilememiştir.

Doğru sınıflandırılan e-posta sayısı:

35 + 170 = **205**

Yanlış sınıflandırılan e-posta sayısı:

30 + 15 = **45**

Doğru sınıflandırma oranı:

205 / 250 = 0,82 = **%82**

**Düzeltilmiş ifade:** Sistem e-postaların tamamını değil, 250 e-postanın 205 tanesini doğru sınıflandırmıştır.

## 2. “Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır.”

**Değerlendirme: Yanlış**

Bu iki olasılığın hesaplanmasında farklı sayılar kullanılır.

Gerçek spamların tespit edilme olasılığı:

35 / 50 = **%70**

Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı:

35 / 65 ≈ **%53,85**

Sonuçlar aynı değildir.

**Düzeltilmiş ifade:** Bu iki olasılık farklı durumları gösterir ve her zaman aynı olmak zorunda değildir. Kullanılan veri setinde biri %70, diğeri %53,85'tir.

## 3. “Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz.”

**Değerlendirme: Yanlış**

%95 güven skoru, modelin verdiği kararın kesinlikle doğru olduğunu göstermez. Model yüksek bir güven skoru verse bile yanlış sınıflandırma yapabilir. Güven skoru, hatasızlık garantisi değildir.

**Düzeltilmiş ifade:** %95 güven skoru yüksek bir güven düzeyini ifade edebilir ancak yanlış karar ihtimalini tamamen ortadan kaldırmaz. Sonuçların kontrol edilmesi gerekir.

## 4. “Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir.”

**Değerlendirme: Yanlış**

Normal bir e-postanın spam olarak işaretlenmesi önemli mesajların gözden kaçmasına neden olabilir. Örneğin ders duyurusu, sınav bilgisi veya üniversiteden gelen önemli bir bilgilendirme spam klasörüne düşebilir.

Kullanılan veri setinde 200 normal e-postanın 30 tanesi yanlışlıkla spam olarak işaretlenmiştir.

30 / 200 = **%15**

Bu oran, normal e-postaların yanlış sınıflandırılmasının göz ardı edilmemesi gerektiğini göstermektedir.

**Düzeltilmiş ifade:** Normal e-postaların yanlışlıkla spam olarak işaretlenmesi önemli bir hatadır ve bu hatayı azaltmak gerekir.

## 5. “Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur.”

**Değerlendirme: Yanlış**

Yapay zekâ sistemleri hatalı kararlar verebilir. Bu çalışmada 30 normal e-posta yanlışlıkla spam olarak işaretlenmiş, 15 gerçek spam ise tespit edilememiştir. Bu sonuçlar sistemin her durumda doğru karar veremediğini göstermektedir.

Özellikle kararın belirsiz olduğu e-postalarda insan kontrolü gereklidir.

**Düzeltilmiş ifade:** Yapay zekâ e-postaları sınıflandırmada yardımcı olabilir ancak hatalı ve belirsiz kararların kontrol edilmesi için insan denetimi gereklidir.

## Genel sonuç

Beş ifadenin tamamı yanlıştır. Veri setinde doğru sınıflandırma oranı %82'dir. Ayrıca gerçek spamı yakalama olasılığı %70 iken spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı %53,85'tir. Bu sonuçlar, sistem kararlarının kontrol edilmesi ve hataların azaltılması gerektiğini göstermektedir.
