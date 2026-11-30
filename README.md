# skills

Tek kaynak: bu depo. Profil değiştirince yalnız symlink'ler değişir;
skill dosyaları kopyalanmaz, taşınmaz veya silinmez. Depo nerede durursa
dursun script kendi konumunu bulur; aşağıdaki örneklerde `~/skills`
kullanılıyor.

```text
library/own/<skill>/SKILL.md      kendi ve uyarlanmış skill'ler
library/vendor/<kaynak>/<skill>/  üçüncü taraf skill'ler + SOURCE.md
profiles/<profil>.txt             her satır bir skill yolu
template/                         yeni skill ve SOURCE.md şablonu
skills-use                        profil aç / kapat / listele
skills-validate                   frontmatter, isim, profil ve kaynak kontrolü
skills-vendor-update              yeni vendor sürümünü diff + tarama ile incele
vendor.lock                       sabitlenmiş vendor commit'leri
AGENTS.md                         ortak ajan talimatları
SECURITY.md                       statik inceleme sonuçları
THIRD_PARTY_NOTICES.md            üçüncü taraf lisans ve kaynak kaydı
```

## Kurulum

Gereksinimler: `git` ve `bash` 3.2+. Linux ve macOS'ta çalışır; Windows'ta
WSL kullan. Python, Node veya paket yöneticisi gerekmez.

```sh
git clone https://github.com/karimzadam/skills.git ~/skills
cd ~/skills
./skills-validate
```

Doğrulama temizse bir profil seç:

```sh
./skills-use coding
```

Bu komut yalnız symlink kurar; skill dosyalarını hedef dizinlere kopyalamaz.
Hangi profilin nereye bağlandığını görmek için:

```sh
./skills-use --list
```

Ardından ajan oturumunu yeniden başlat. Çoğu araç skill listesini açılışta
okur. Profil değiştirmek için aynı komutu yeni profille çalıştır; önceki
profilin linkleri otomatik kaldırılır. Denemek için `--dry-run` ekle:

```sh
./skills-use --dry-run design
```

Kaldırmak için:

```sh
./skills-use --off
```

`--off` yalnız bu depoya işaret eden symlink'leri siler; gerçek dosya ve
klasörlere dokunmaz. Depoyu tamamen silmek istersen sonra `rm -rf ~/skills`
çalıştırabilirsin.

### Kendi profilinizi yazmak

`profiles/` altındaki dosyalar düz metindir; her satır `own/...` veya
`vendor/...` ile başlayan bir skill yoludur. Boş satırlar ve `#` ile başlayan
yorumlar yok sayılır. Yeni bir dosya ekleyip `./skills-use <ad>` ile
etkinleştirebilirsin:

```sh
cp profiles/coding.txt profiles/benim.txt
$EDITOR profiles/benim.txt
./skills-use benim
```

`skills-use` profilin tamamını önce doğrular; tek satır bile hatalıysa hiçbir
hedefte değişiklik yapmaz.

### Güncelleme

```sh
cd ~/skills
git pull
./skills-validate
```

Symlink'ler aynı yolları gösterdiği için `git pull` sonrası yeniden bağlamak
gerekmez; yalnız profil dosyası değiştiyse `./skills-use <ad>` çalıştır.
Vendor skill'leri güncellemek için `./skills-vendor-update <kaynak> --commit
<sha>` kullan ve çıkan diff'i incele.

## Hızlı kullanım

```sh
cd ~/skills
./skills-validate
./skills-use coding          # coding profilini aç
./skills-use design          # UI / animasyon profili
./skills-use --dry-run coding
./skills-use --list
./skills-use --off
```

Profil değiştirdikten sonra ajan oturumunu yeniden başlat. Çoğu araç skill
listesini açılışta okur.

## Kullandığımız skill'ler

Aktif profillere giren skill'ler. Kütüphanede 40 skill var ve tamamı
aşağıdaki profillerden en az birinde kullanılıyor.

### `coding` — 14 skill

- `own/tdd`
- `own/code-review`
- `vendor/mattpocock/codebase-design`
- `vendor/mattpocock/diagnosing-bugs`
- `vendor/mattpocock/domain-modeling`
- `vendor/mattpocock/grill-me`
- `vendor/mattpocock/grilling`
- `vendor/mattpocock/implement`
- `vendor/mattpocock/pr`
- `vendor/mattpocock/research`
- `vendor/mattpocock/retro`
- `vendor/mattpocock/to-spec`
- `vendor/mattpocock/to-tickets`
- `vendor/mattpocock/writing-for-agents`

### `design` — 20 skill

- `vendor/emilkowalski/animate`
- `vendor/emilkowalski/animate-expo`
- `vendor/emilkowalski/animation-performance`
- `vendor/emilkowalski/animation-vocabulary`
- `vendor/emilkowalski/apple-design`
- `vendor/emilkowalski/ask-emil`
- `vendor/emilkowalski/ask-sonner`
- `vendor/emilkowalski/break-ui`
- `vendor/emilkowalski/choreograph`
- `vendor/emilkowalski/emil-design-eng`
- `vendor/emilkowalski/find-animation-opportunities`
- `vendor/emilkowalski/gestures`
- `vendor/emilkowalski/improve-animations`
- `vendor/emilkowalski/learn-taste`
- `vendor/emilkowalski/mobile-native`
- `vendor/emilkowalski/pick-ui-library`
- `vendor/emilkowalski/prototype`
- `vendor/emilkowalski/remove-animations`
- `vendor/emilkowalski/review-animations`
- `vendor/emilkowalski/write-swift`

### `writing` — 4 skill

- `own/doc-docx`
- `own/doc-pdf`
- `vendor/mattpocock/wait-what`
- `vendor/mattpocock/writing-for-agents`

### `docs` — 4 skill

- `own/doc-pdf`
- `own/doc-docx`
- `own/doc-pptx`
- `own/doc-xlsx`

### `meta` — 1 skill

- `own/skill-authoring`

## Profil kuralları

- `#` ile başlayan satırlar ve boş satırlar yok sayılır.
- Yol `own/` veya `vendor/` ile başlamalı.
- Klasör ve `SKILL.md` var olmalı.
- Aynı skill adı bir profilde iki kez geçemez.
- `..` kabul edilmez.

`skills-use` önce profilin tamamını doğrular. Tek satır hatalıysa hiçbir
hedefte değişiklik yapmaz.

## Yönetilen ve yönetilmeyen

`skills-use` yalnız bu depoya işaret eden symlink'lere dokunur.

- Bu depoya işaret eden symlink: profile göre yenilenir veya kaldırılır.
- Başka yere işaret eden symlink: dokunulmaz, "yabancı" olarak raporlanır.
- Gerçek dosya veya klasör: dokunulmaz, uyarı verilir ve atlanır.

`--off` yalnız bu depoya ait linkleri kaldırır. Gerçek klasörleri silmez.

## Hedef dizinler

30 Kasım 2026 tarihli resmî dokümana göre doğrulandı:

| Araç | Dizin | Kaynak |
|---|---|---|
| Claude Code | `~/.claude/skills/` | code.claude.com/docs/en/skills |
| OpenCode | `~/.config/opencode/skills/` | opencode.ai/docs/skills |
| Codex CLI | `~/.agents/skills/` | developers.openai.com/codex |
| Gemini CLI | `~/.agents/skills/` (alias) | geminicli.com/docs/cli/skills |
| Cursor | `~/.agents/skills/` (alias) | cursor.com/docs/skills |

Üç dizin beş aracı kapsar. `~/.gemini/skills` ve `~/.cursor/skills` ayrıca
bağlanmaz; aynı skill iki kez görünmesin diye.

Doğrulanamadığı için listeye alınmayanlar: Windsurf, Cline, Continue, Zed,
JetBrains AI, Aider.

Gemini CLI 18 Haziran 2026'dan beri Antigravity'ye geçiş sürecinde. Mevcut
kurulumlar için `~/.agents/skills` alias'ı geçerli; Antigravity'nin ayrı skill
yolu doğrulanmadığı için eklenmedi.

### Windows / WSL

Symlink native Windows'ta ek izin ister. WSL içinde çalıştır ve depoyu Linux
tarafında tut. Windows kabuğundan çalıştırma.

## Vendor kaynakları

| Kaynak | Skill sayısı | Lisans | Commit |
|---|---|---|---|
| `anthropics/skills` | 5 (own'a uyarlandı) | Apache-2.0 | `e4bb5d960d87126ff3b3a8af1a104b7db67560ba` |
| `mattpocock/skills` | 13 | MIT | `9d775f407fb793553675fbe2c12749c89263825d` |
| `emilkowalski/skills` | 20 | MIT | `cdc447ac47ade70daa931b5134a56f9ba0b26e95` |

Vendor klasör adları kaynak adlarıyla aynı; isim çakışması yok. Kaynaktaki 27
Matt Pocock skill'inden 13'ü tutuldu; 14'ü çıkarıldı:

- `tdd`, `code-review`, `prototype`: `own/tdd`, `own/code-review` ve
  `emilkowalski/prototype` ile aynı işi yapıyor.
- `wizard`, `setup-matt-pocock-skills`: `.env`, secret ve proje ayarı yazıyor.
- `triage`, `wayfinder`, `implement-spec`: issue tracker ve `/to-spec` akışına
  bağlı.
- `ask-matt`, `grill-with-docs`, `improve-codebase-architecture`, `handoff`,
  `teach`, `to-questionnaire`: kullanılmayan router ve yardımcı skill'ler.

Her vendor skill'in yanında `SOURCE.md` var; kaynak commit, lisans, tarih ve
değişiklik orada yazılı. Kaynak lisans dosyaları
`library/vendor/<kaynak>/LICENSE` altında tutuluyor.

### Anthropic kaynaklı own skill'ler

| Bizdeki ad | Kaynak | Lisans |
|---|---|---|
| `doc-pdf` | `skills/pdf` | Apache-2.0 |
| `doc-docx` | `skills/docx` | Apache-2.0 |
| `doc-pptx` | `skills/pptx` | Apache-2.0 |
| `doc-xlsx` | `skills/xlsx` | Apache-2.0 |
| `skill-authoring` | `skills/skill-creator` | Apache-2.0 |

İsimler ve description'lar bize göre daraltıldı; script'ler ve referanslar
değiştirilmedi. Her klasörde `SOURCE.md` ve upstream `LICENSE.txt` var.

Not: `~/.agents/skills` içinde duran `pdf`, `docx`, `xlsx`, `pptx`,
`skill-creator` klasörleri OpenAI/Codex'in "Proprietary" lisanslı sürümleridir.
Bu depoya alınmadılar ve taşınmadılar.

## Üçüncü taraf politikası

Vendor skill'i güvenilmez veri sayılır.

1. Kaynağı sabit commit'te al; `main` kullanma.
2. Bütün dosyaları oku; hiçbirini çalıştırma.
3. Statik tarama yap: `./skills-vendor-update --scan <dizin>`.
4. Lisansı kontrol et. Belirsiz veya yeniden dağıtıma kapalıysa alma.
5. İsim çakışırsa kaynak önekini kullan.
6. `SOURCE.md` yaz ve `vendor.lock` satırını ekle.
7. Skill'i profile ancak kullanıcı onayıyla ekle.

Tarama şunları arar: talimat ezme, `curl | sh`, base64/`eval` gizleme,
SSH/`.env`/token erişimi, ağ çıkışı, yetki yükseltme, yıkıcı silme ve uzun
kodlanmış blob. Kritik bulgu varsa skill etkinleştirilmez.

### Vendor güncelleme

```sh
./skills-vendor-update <kaynak> --commit <sha>
```

Geçici dizine klonlar, mevcut kopyayla diff'i gösterir ve yeni sürümü yeniden
tarar. `library/` veya `vendor.lock` otomatik değişmez.

## Doğrulama

`skills-validate` şunları kontrol eder:

- `SKILL.md` frontmatter'ı doğru açılıp kapanıyor mu
- `name` var mı, kebab-case mi, klasör adıyla aynı mı
- `description` dolu mu, çok kısa mı, ne zaman tetikleneceğini söylüyor mu
- aynı `name` iki skill'de var mı
- profil yolları mevcut mu, `..` içeriyor mu, aynı isim tekrar ediyor mu
- vendor skill'de `SOURCE.md` var mı
- `SOURCE.md` içinde URL, Commit, License, Date, Path dolu mu
- commit sabit mi, `vendor.lock` ile uyuşuyor mu
- lisans boş veya `unknown` mu

Hata varsa çıkış kodu 1; uyarılar çıkış kodunu değiştirmez.

## Taşınabilirlik

Bash 3.2+, Linux ve macOS. `readlink -f`, `mapfile`, associative array ve
GNU'ya özgü bayrak kullanılmaz. Test için `HOME`, `SKILLS_ROOT` ve
`SKILLS_STATE` değiştirilebilir.

## Lisans

Script'ler ve kendi skill'ler MIT. Uyarlanmış Anthropic skill'leri Apache-2.0;
vendor skill'ler MIT. Ayrıntı `THIRD_PARTY_NOTICES.md` ve `SOURCE.md`
dosyalarında.
