# Modül 8: Sosyal Mühendislik Sohbet Simülasyonu

> **İGÜ Genç Yazılımcılar Kulübü • ÜNİDES Projesi** — “Güvenli Dijital Gelecek: Gençler İçin Siber Güvenlik ve Yapay Zekâ Okuryazarlığı Atölyesi” 2. hafta uygulamalı atölye (8–12 Şubat 2027) için eğitim simülasyonu.

⚠️ **Bu bir eğitim simülasyonudur.** Hiçbir gerçek kurumu taklit etmez, hiçbir veri toplamaz veya kaydetmez.

| | |
|---|---|
| **Tür** | İnteraktif Diyalog |
| **Süre** | 5–7 dakika |
| **Zorluk** | Orta |
| **Hedeflenen kazanım** | Tek kullanımlık doğrulama kodlarının (OTP/2FA) asla kimseyle paylaşılmaması ve sosyal mühendislik manipülasyonlarına karşı duruş. |
| **Sorumlu** | _(doldurulacak)_ |
| **Son teslim** | 15 Ocak 2027 |

Detaylı görev tanımı: [docs/gorev-tanimi.pdf](docs/gorev-tanimi.pdf)

## Amaç
Katılımcının, kendini yetkili gibi tanıtan birinin baskı ve manipülasyon taktiklerini tanıması ve doğrulama kodunu hiçbir koşulda paylaşmaması hedeflenir.

Ana mesaj: “Doğrulama kodunu isteyen kişi, kim olursa olsun saldırgandır. Gerçek IT ekibi kodunu asla sormaz.”

## Kullanıcı akışı (3 adım)
1. **Senaryo Ekranı:** Sohbet arayüzü ve saldırganın ilk mesajı gösterilir.
2. **Karar / Etkileşim:** 3–4 tur süren, dallanan çoktan seçmeli diyalog. Örnek seçenekler: “Kodu gönder”, “Neden kod istiyorsunuz?”, “Konuşmayı bırak, resmi kanaldan ara ve bildir”.
3. **Anında Geri Bildirim:** Üç olası sonuç: “Hesabın ele geçirildi”, “Kıl payı kurtuldun” veya “Saldırıyı savuşturdun”. Kullanıcının karar yolu adım adım özetlenir.

## Tuzak noktaları
| Tuzak | Nasıl fark edilir? |
|---|---|
| SMS’teki uyarı | Kodun kendisi “Bu kodu kimseyle paylaşmayın” diyor; bu uyarı her şeyden önce gelir. |
| Otorite iddiası | “IT Destek” veya “Kulüp Yöneticisi” olduğunu söylemek kanıt değildir; profil adı herkes tarafından yazılabilir. |
| Aciliyet ve tehdit | “10 dakika içinde hesabın kapanacak” baskısı düşünmeden hareket ettirmek içindir. |
| Sempati / yardım isteği | Duygusal yakınlık kurmak klasik bir manipülasyon taktiğidir. |
| Kanal uyumsuzluğu | Resmi birimler DM veya kişisel numaradan yazmaz; iletişim resmi kanallardan yürür. |

## Teknoloji
- **HTML + CSS + JavaScript**

## Klasör yapısı
```
index.html
css/style.css
js/script.js
assets/        → görseller, ses dosyaları, logolar
docs/          → görev tanımı PDF
```

## KVKK kuralları (zorunlu)
- ❌ Hiçbir veri bir yere gönderilmez veya kaydedilmez (isim, numara, e-posta, şifre, IP…).
- ❌ Harici bağlantı yok: analitik, Google Fonts, CDN.
- ❌ Gerçek kurum/banka/marka logosu veya tasarımı kopyalanmaz; kurgusal isimler kullanılır.
- ❌ Gerçek tarayıcı izinleri (konum, kamera, rehber) istenmez.
- ✅ Her ekranın altında: “Bu ekran İGÜ Genç Yazılımcılar Kulübü ÜNİDES Projesi kapsamında eğitim simülasyonu amacıyla hazırlanmıştır. Hiçbir veriniz kaydedilmemektedir.”
- ✅ Teslimden önce DevTools → **Network** sekmesinde dışarı giden istek olmadığı kontrol edilir.

## Kontrol noktaları
| Tarih | Beklenen |
|---|---|
| 7 Aralık 2026 | Geliştirmeye başlama |
| 18 Aralık 2026 | 1. kontrol: 3 adımlı akış çalışıyor |
| 8 Ocak 2027 | 2. kontrol: içerik ve tasarım tamam |
| 15 Ocak 2027 | Son teslim + KVKK denetimi |
| 29 Ocak 2027 | 100 telefonla saha testi |

## Teslim kriterleri
- [ ] 3 adımlı akış uçtan uca çalışıyor
- [ ] Tüm tuzak noktaları geri bildirim ekranında doğru gösteriliyor
- [ ] Android + iOS telefonda ve 1 dizüstünde test edildi
- [ ] Network sekmesinde dışarı giden istek yok (ekran görüntüsü)
- [ ] KVKK alt bilgisi tüm ekranlarda görünüyor
