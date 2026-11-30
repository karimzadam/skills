# Vendor skills

Bu klasör üçüncü taraf skill'ler için ayrılmıştır.

Yerleşim:

```text
library/vendor/<kaynak>/<skill>/SKILL.md
library/vendor/<kaynak>/<skill>/SOURCE.md
library/vendor/<kaynak>/<skill>/LICENSE*
```

Kurallar:

- Kaynak sabit commit'te alınır; `main`, `master` veya `latest` kullanılmaz.
- Skill'in bütün dosyaları okunur, hiçbir script çalıştırılmaz.
- `skills-vendor-update --scan <dizin>` ile statik tarama yapılır.
- Lisansı belirsiz veya yeniden dağıtıma kapalı skill eklenmez.
- İsim çakışırsa `<kaynak>-<ad>` kullanılır ve `name` klasörle eşleşir.
- `SOURCE.md` ve `vendor.lock` aynı commit'i göstermelidir.
- Skill profile ancak kullanıcı onayıyla eklenir.
