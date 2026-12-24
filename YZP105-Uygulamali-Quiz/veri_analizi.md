# Görev 1 – Veri Analizi ve Olasılık

## 1. Kullanılan veri seti

Öğrenci numarasının son rakam aralığı **3–5** olduğu için bu aralığa ait veri seti kullanılmıştır.

| Veri | Sayı |
|---|---:|
| Toplam e-posta | 250 |
| Gerçek spam | 50 |
| Spam olarak işaretlenen | 65 |
| Tespit edilemeyen gerçek spam | 15 |

Toplam normal e-posta sayısı:

250 − 50 = **200**

## 2. Sınıflandırma sayılarının hesaplanması

**Doğru tespit edilen spam e-postalar:**

Gerçek spam sayısından tespit edilemeyen spam sayısı çıkarılır.

50 − 15 = **35**

**Yanlışlıkla spam olarak işaretlenen normal e-postalar:**

Spam olarak işaretlenen toplam e-posta sayısından doğru tespit edilen spam sayısı çıkarılır.

65 − 35 = **30**

**Doğru sınıflandırılan normal e-postalar:**

Toplam normal e-posta sayısından yanlışlıkla spam işaretlenen normal e-postalar çıkarılır.

200 − 30 = **170**

## 3. Dört sınıflandırma sonucu

| Sınıflandırma sonucu | E-posta sayısı |
|---|---:|
| Doğru tespit edilen spam (TP) | 35 |
| Yanlışlıkla spam işaretlenen normal e-posta (FP) | 30 |
| Doğru sınıflandırılan normal e-posta (TN) | 170 |
| Tespit edilemeyen gerçek spam (FN) | 15 |
| **Toplam** | **250** |

Kontrol: 35 + 30 + 170 + 15 = **250**

Doğru sınıflandırılan e-posta sayısı:

35 + 170 = **205**

Yanlış sınıflandırılan e-posta sayısı:

30 + 15 = **45**

## 4. Olasılıkların işlem basamaklarıyla hesaplanması

### A. Bir e-postanın gerçekten spam olma olasılığı

Gerçek spam sayısı toplam e-posta sayısına bölünür.

P(Spam) = 50 / 250 = 0,20 = **%20**

### B. Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı

Doğru tespit edilen spam sayısı gerçek spam sayısına bölünür.

P(Tespit | Gerçek spam) = 35 / 50 = 0,70 = **%70**

### C. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

Doğru tespit edilen spam sayısı spam olarak işaretlenen toplam e-posta sayısına bölünür.

P(Gerçek spam | Spam işaretlendi) = 35 / 65 ≈ 0,5385 = **%53,85**

### D. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

Yanlışlıkla spam işaretlenen normal e-posta sayısı toplam normal e-posta sayısına bölünür.

P(Spam işaretlendi | Normal) = 30 / 200 = 0,15 = **%15**

## 5. Sonuç

Sistem 50 gerçek spam e-postanın 35 tanesini tespit etmiştir. Bunun yanında 30 normal e-postayı da yanlışlıkla spam olarak işaretlemiştir. Dört sınıflandırma sonucunun toplamı 250'dir. Bu veri setinde sistemin doğru sınıflandırma sayısı 205, yanlış sınıflandırma sayısı 45'tir.
