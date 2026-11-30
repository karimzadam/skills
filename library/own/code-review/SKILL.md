---
name: code-review
description: >-
  Use only when the user asks to review a diff, pull request, commit, or
  existing code for bugs, regressions, security issues, or missing tests.
  Do not use for writing new features, documentation, or general questions.
license: MIT
---

# Code review

Bu skill mevcut kodu değiştirmek için değil, riski bulmak için kullanılır.
Kullanıcı ayrıca istemedikçe kod değiştirme; bulguyu ve öneriyi yaz.

## İnceleme sırası

1. **Doğruluk.** Kod, iddia ettiği işi yapıyor mu? Sınır durumları,
   `None`/boş değer, hata yolları ve eşzamanlılık kontrol edilir.
2. **Regresyon.** Mevcut davranış bozuluyor mu? Çağrılan yerler ve
   varsayılan değerler kontrol edilir.
3. **Güvenlik.** Girdi doğrulama, yetki, dosya yolu, komut çalıştırma,
   gizli bilgi ve ağ isteği kontrol edilir.
4. **Test.** Yeni davranış test edilmiş mi? Test, hatayı gerçekten
   yakalayacak mı, yoksa sadece kodu tekrar mı ediyor?
5. **Okunabilirlik.** İsim, kapsam, yorum ve gereksiz karmaşıklık.
   Zevk meselesi olan önerileri "tercih" olarak ayır.

## Bulgu biçimi

Her bulgu için:

```text
[Seviye] Kısa başlık
Yer: dosya:satır
Kanıt: Sorunun görüldüğü kod veya davranış.
Etki: Hangi durumda ne bozulur.
Öneri: En küçük düzeltme.
```

Seviyeler:

- **Kritik:** Veri kaybı, güvenlik açığı veya çalışmayan ana akış.
- **Yüksek:** Yaygın kullanılan yolda hata veya regresyon.
- **Orta:** Sınır durumda hata, eksik test, bakımı zor kod.
- **Düşük:** Okunabilirlik, tutarlılık, küçük sadeleştirme.

## Kurallar

- Kanıt olmadan iddia etme. Emin değilsen "doğrulanmadı" yaz.
- Aynı sorunu birden çok yerde tekrarlama; bir kez yaz, etkilenen yerleri say.
- Övgü ve genel tavsiye ekleme. Yalnızca bulgu ve gerekçe yaz.
- Test eksikliğini ayrı bulgu olarak yaz; "test yok" tek başına yeterli
  değilse hangi davranışın test edilmediğini söyle.
- Kullanıcı istemedikçe düzeltme uygulama; önce bulguları sun.
