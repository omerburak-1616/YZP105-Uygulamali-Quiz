# Görev 3 – Karar Mekanizması Tasarlama

## 1. Kullanılan spam skorları

| E-posta | A | B | C | D | E | F |
|---|---:|---:|---:|---:|---:|---:|
| Spam skoru | %98 | %85 | %67 | %52 | %29 | %8 |

İki sistemin amacı farklı olduğu için karar aralıkları da farklı belirlenmiştir.

## 2. Sistem 1 – Daha fazla spam mesajı engelleme

Bu sistemin amacı daha fazla spam mesajını engellemektir. Bu nedenle spam kararı için eşik daha düşük tutulmuştur.

- **Spam:** %60–%100
- **İnsan kontrolü:** %30–%59
- **Normal e-posta:** %0–%29

## 3. Sistem 2 – Normal mesajların yanlışlıkla engellenmesini azaltma

Bu sistemin amacı normal e-postaların yanlışlıkla engellenmesini azaltmaktır. Bu nedenle doğrudan spam kararı için daha yüksek bir skor aranır.

- **Spam:** %85–%100
- **İnsan kontrolü:** %50–%84
- **Normal e-posta:** %0–%49

## 4. İki sistemin karşılaştırılması

| E-posta | Spam skoru | Sistem 1 | Sistem 2 |
|---|---:|---|---|
| A | %98 | Spam | Spam |
| B | %85 | Spam | Spam |
| C | %67 | Spam | İnsan kontrolü |
| D | %52 | İnsan kontrolü | İnsan kontrolü |
| E | %29 | Normal e-posta | Normal e-posta |
| F | %8 | Normal e-posta | Normal e-posta |

## 5. Sistem tercihi

Ben Sistem 2'yi tercih ederim. Çünkü normal e-postaların yanlışlıkla spam olarak engellenmesini azaltmayı amaçlamaktadır. Özellikle üniversite ortamında ders duyuruları, sınav bilgileri ve önemli bilgilendirme mesajlarının kaybolmaması gerekir.

Sistem 2, %85 ve üzerindeki skorları spam olarak değerlendirirken orta seviyedeki skorları insan kontrolüne bırakır. Böylece belirsiz e-postaların doğrudan engellenmesi yerine kontrol edilmesi sağlanır.
