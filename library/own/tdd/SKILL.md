---
name: tdd
description: >-
  Use only when writing or changing code and the user asks for test-driven
  development, red-green-refactor, or writing tests before implementation.
  Do not use for documentation, data analysis, or reviewing existing code
  without tests.
license: MIT
---

# Test-driven development

Bu skill yalnızca kod yazarken veya mevcut kodu değiştirirken kullanılır.
Amaç, kodun doğruluğunu sonradan değil, testle birlikte kanıtlamaktır.

## Ne zaman kullanılmaz

- Sadece doküman, tez metni veya rapor yazılıyorsa.
- Veri analizi veya notebook çıktısı inceleniyorsa.
- Kullanıcı açıkça "önce test yazma" dediyse.

## Döngü

1. **Davranışı tanımla.** Tek cümleyle neyin değişeceğini yaz. Belirsizse
   kullanıcıya sor; varsayımla test yazma.
2. **En küçük testi yaz.** Test, henüz var olmayan davranışı göstermeli.
   Testin adı davranışı anlatmalı; `test1` gibi isim kullanma.
3. **Kırmızı.** Testi çalıştır. Beklenen nedenle başarısız olduğunu gör.
   Derleme hatası da kırmızıdır, ama testin gerçekten çalıştığını doğrula.
4. **Yeşil.** Testi geçirecek en küçük kodu yaz. Gereksiz genelleme yapma.
5. **Refactor.** Testler yeşilken kodu sadeleştir. Davranış değişirse
   yeniden kırmızıdan başla.

## Kurallar

- Test geçmeden yeni özellik ekleme.
- Testi, kodun mevcut davranışına uydurmak için değiştirme; davranış
  gerçekten değiştiyse bunu açıkça söyle.
- Mock'u yalnızca dış servis, zaman, dosya sistemi veya ağ gibi sınırlarda
  kullan. Kendi yazdığın saf fonksiyonu mock'lama.
- Her test tek bir davranışı kontrol etsin. Bir testte birden çok `assert`
  varsa hepsi aynı davranışın parçası olmalı.
- Test çalıştırılamıyorsa (eksik bağımlılık, ortam yok) bunu saklama;
  neyin eksik olduğunu ve testi nasıl çalıştıracağını yaz.

## Çıktı

- Eklenen/değişen testler ve nedenleri.
- Test komutu ve sonucu.
- Kapsam dışı bıraktığın davranışlar.
