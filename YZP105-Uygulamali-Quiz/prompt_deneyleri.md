# Görev 4 – Prompt Deneyi

## 1. Hazırlanan kurgusal e-postalar

### E-posta 1 – Açıkça spam

**Konu:** Ödülünüzü Hemen Alın!

Tebrikler! Büyük ödül kazandınız. Ödülünüzü almak için hemen aşağıdaki bağlantıya tıklayın ve kişisel bilgilerinizi girin. Bu fırsat yalnızca bugün geçerlidir.

### E-posta 2 – Normal

**Konu:** Yarınki Ders Hakkında

Merhaba,

Yarın yapılacak dersimiz normal saatinde gerçekleştirilecektir. Derste önceki konuların kısa bir tekrarı yapılacak ve yeni konuya geçilecektir.

İyi günler.

### E-posta 3 – Belirsiz

**Konu:** Ödeme Belgesi Hakkında

Merhaba,

Geçen hafta yaptığımız görüşmeye istinaden ödeme belgesini ekte iletiyorum. Belgeyle ilgili bir eksiklik varsa bu e-postaya cevap verebilirsiniz.

İyi çalışmalar.

## 2. Basit prompt

“Verilen e-postayı incele. Spam mı, normal mi olduğunu belirt.”

## 3. Geliştirilmiş prompt

“Bir e-posta filtreleme sisteminde görev yapan yapay zekâ asistanısın. Verilen e-postayı konu ve içerik bakımından incele. Gönderenin güvenilirliği hakkında bilgi verilmemişse bu konuda varsayım yapma. E-postayı spam, normal veya belirsiz olarak sınıflandır. Kararının nedenini kısa ve açık şekilde belirt. Yeterli kanıt bulunmuyorsa kesin karar vermek yerine insan kontrolü öner.”

## 4. İki promptun aynı e-postalarda denenmesi

Aşağıdaki yanıtlar, aynı üç kurgusal e-posta üzerinde yapılan örnek prompt denemesinin kayıtlarıdır.

### Basit prompt sonuçları

| E-posta | Örnek yanıt | Değerlendirme |
|---|---|---|
| E-posta 1 | Spam | Ödül vaadi ve kişisel bilgi istemesi şüphelidir. |
| E-posta 2 | Normal | Ders bilgilendirmesi içermektedir. |
| E-posta 3 | Spam | Ek ve ödeme belgesi ifadesi nedeniyle şüpheli olarak değerlendirilmiştir. |

### Geliştirilmiş prompt sonuçları

| E-posta | Örnek yanıt | Gerekçe |
|---|---|---|
| E-posta 1 | Spam | Ödül kazanıldığı iddiası, acele ettirme ve kişisel bilgi isteme ifadeleri şüphelidir. |
| E-posta 2 | Normal | İçerik, ders saatine ilişkin olağan bir bilgilendirmedir. |
| E-posta 3 | Belirsiz – İnsan kontrolü | Ödeme belgesi ve ek ifadesi tek başına spam olduğunu kanıtlamaz. Gönderen ve ek kontrol edilmelidir. |

## 5. Sonuçların karşılaştırılması

Basit prompt, e-postaları yalnızca spam veya normal olarak değerlendirmektedir. Bu nedenle belirsiz e-postada yeterli kanıt olmadan spam kararı vermiştir.

Geliştirilmiş prompt ise belirsiz seçeneğini kullanmakta ve kesin karar verilemediğinde insan kontrolü önermektedir. Böylece yalnızca e-posta metnine bakarak kesin olmayan bir karar verilmesinin önüne geçilmeye çalışılmıştır.

## 6. Üçüncü prompt

İlk iki denemede belirsiz e-postanın değerlendirilmesinde eksiklik olduğu görülmüştür. Bu nedenle üçüncü prompt hazırlanmıştır:

“E-postayı spam, normal veya belirsiz olarak sınıflandır. Karar verirken yalnızca e-postada açıkça bulunan bilgilere dayan. Ödeme, fatura veya ek dosya bulunmasını tek başına spam kanıtı olarak kabul etme. Şüpheli bağlantı, kişisel veya finansal bilgi talebi, yanıltıcı ödül vaadi ve acele ettirme gibi işaretleri değerlendir. Gönderenin güvenilirliği veya ek dosyanın içeriği bilinmiyorsa bunu açıkça belirt ve e-postayı insan kontrolüne yönlendir. Sonucu kısa gerekçeyle açıkla.”

## 7. Üçüncü promptun belirsiz e-postada denenmesi

**Kullanılan e-posta:** E-posta 3 – Ödeme Belgesi Hakkında

**Örnek yanıt:**

**Sonuç: Belirsiz – İnsan kontrolü gerekli.**

E-postada ödeme belgesi ve ek dosyadan bahsedilmektedir. Ancak bu ifadeler tek başına spam olduğunu göstermez. Gönderenin kimliği ve ek dosyanın içeriği hakkında yeterli bilgi bulunmamaktadır. Bu nedenle e-posta doğrudan spam olarak işaretlenmemeli, insan tarafından kontrol edilmelidir.

## 8. Genel değerlendirme

Prompt geliştirme sonucunda sınıflandırmanın yanında gerekçe sunulmasının ve belirsiz durumların ayrı değerlendirilmesinin önemli olduğu görülmüştür. Üçüncü prompt, belirsiz e-postada yeterli kanıt bulunmadığında kesin karar vermek yerine insan kontrolü önermektedir.
