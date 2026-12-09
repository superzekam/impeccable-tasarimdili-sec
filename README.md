# Impeccable

Yapay zekâ ajanlarıyla inşa ederken teslim ettiğiniz işin kalite ölçütü. Agent'ınızın içinde Impeccable gereksiz tasarım klişelerini kaldırır, mevcut işleri iyileştirir, yenilerini oluşturur ve sonucu `critique` ile `audit` kullanarak kontrol eder.

Proje dizininizin kökünden:

```bash
npx impeccable install
```

Kodlama araçlarınıza ilgili skill'leri kurar. Hesap gerektirmez.

Kodlama aracınızı yeniden yükleyin, ardından agent'ınızda `/impeccable init` komutunu çalıştırın (Codex'te `$impeccable init`).

Claude Code, Cursor, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, Grok Build, OpenCode, Google Antigravity, Kiro, Trae, Rovo Dev, Qoder, Mistral Vibe, Pi, Hermes Agent, DeepSeek Harness ve Muse ile çalışır.

| Impeccable olmadan | Impeccable ile |
|---|---|
| ![Impeccable olmadan yapılmış Villa Castagneto: krem arka plan, ince serif başlık, italik vurgu, iki kapsül düğme ve yuvarlak kartlarda düz vektör illüstrasyonlar](https://github.com/pbakaus/impeccable/blob/main/cases/villa-castagneto-without.png?raw=true) | ![Impeccable ile yapılmış Villa Castagneto: sıcak zemin, dekoratif düzen, kontrastlı tipografi ve özgün illüstrasyonlar](https://github.com/pbakaus/impeccable/blob/main/cases/villa-castagneto-with.png?raw=true) |

Aynı model (Fable 5.1), aynı brief: Ligurya kıyısında on dört odalı bir aile pansiyonu. Impeccable olmadan, güvenli ama klişe bir tasarım ortaya çıkar: krem sayfa, ince serif yazı tipi, italik vurgu, kapsül düğmeler. Impeccable ile tasarım özgünleşir: çarpıcı bir kahve rengi, cesur bir başlık, niş karakterler ve mekânı gerçekten anlatan illüstrasyonlar.

Tam bir proje için [Neo Mirai vaka çalışmasına](https://impeccable.style/cases/neo-mirai) bakın: mockup'tan yayımlanmış sayfaya dönüştürülen bir konferans sitesi.

## Neden

Her şey için Inter. Mor-mavi geçişler. İç içe kartlar, renkli arka planlarda gri metinler ve her başlığın üzerinde yuvarlak kare simge kutuları. Bir ajanı yönlendirecek başka bilgi vermeden sayfa istediğinizde, standart çözümü alırsınız. Impeccable, tasarımı anlamlı bir dil, hedefli kurallar ve gerçek denetimlerle yeniden yönlendirir.

- **İstediğiniz şey için kelimeler.** "Görselliği güzelleştir" ajanınıza tahmin yaptırır. `/impeccable bolder the pricing cards` yalnızca o hareket için yazılmış bir playbook'u yükler ve tek bir hedefe uygular.
- **Bir inceleyici.** `critique` tasarımı kullanılabilirlik ölçütlerine göre puanlar ve önce nelerin düzeltilmesi gerektiğini sıralar. `audit`; erişilebilirlik, performans, tema desteği ve duyarlı davranış denetimi yapar; bulguları katılıklarına göre sıralar.
- **Bir klişe algılayıcı.** Yukarıdaki işaretlerin yanı sıra sıkışık dolgu ve atlanmış başlıklar gibi kalite sorunlarını da 62 deterministik kuralla yakalar. LLM veya API anahtarı gerekmez.

Impeccable; mevcut arayüzlerde en güçlü sonucu verir: bir sayfayı veya bileşeni işaretleyip üzerinde yineleme yapabilirsiniz. Yeni sayfalar da oluşturur; [Yeni bir şey geliştirmek](https://impeccable.style/docs/new-work) sayfasına bakın.

```
/impeccable critique the pricing cards
```

## Nasıl çalışır

Her proje için `/impeccable init` komutunu yalnızca bir kez çalıştırın. Kodunuzu okur, çıkarılamayan bilgileri—ürünün kimleri için olduğunu, ne yapması gerektiğini ve kısıtları—sorar, ardından bunları `PRODUCT.md` dosyasına kaydeder. Sonraki her komut bu bağlamı kullanır.

Ardından bir komut ve hedef belirtin:

```
/impeccable critique the onboarding flow
/impeccable quieter the landing page
/impeccable polish settings
/impeccable harden checkout
```

Ya da istediğinizi doğrudan anlatın: `/impeccable redo this hero section`. Dar ve belirgin hedefler daha iyi sonuç verir; bir sayfaya yüzeysel bakmak yerine tek bir bölümü yakından incelemek daha iyidir. Sık kullandığınız bir komutu `/audit` gibi bağımsız bir kısayol olarak sabitlemek için `impeccable pin` komutunu kullanın.

### 24 komut

| | Komutlar |
|---|---|
| **Yön ver** | `bolder` güvenli tasarımları güçlendirir · `quieter` yüksek sesli tasarımları sakinleştirir · `distill` gereksiz öğeleri kaldırır · `colorize` gri arayüze renk getirir · `typeset` yazı tiplerini, hiyerarşiyi ve dikey ritmi düzeltir · `overscroll` kaydırma ve etkileşime sahip sayfaları düzenler |
| **İncele** | `critique` puanlanan bir UX incelemesi yapar · `audit` teknik bir kalite raporu verir |
| **Bitir** | `polish` yayımlamadan önceki son geçiştir · `harden` hata durumlarını, i18n'i, taşmaları ve uç durumları kapsar · `clarify` belirsiz metinleri yeniden yazar · `adapt` ekran boyutlarını ve cihazları ele alır · `onboard` kullanıcıları ilk kez kullanıma hazırlar |
| **Canlı yinele** | `live` tarayıcıda bir öğe seçip varyantlar arasında geçiş yapmanızı sağlar · `generate` el ile seçim yapmadan adlandırılmış bir öğe için varyantlar üretir |
| **Planla ve kur** | `shape` kodlamadan önce UX'i planlar · `init` `PRODUCT.md` dosyasını oluşturur · `document` `DESIGN.md` dosyasını oluşturur · `extract` tekrar eden kalıpları tasarım sisteminize çıkarır |

24. komut olan `craft`, düz bir geliştirme isteğinin kullanımdan kaldırılmış bir takma adıdır. Agent'ınızda yalnızca `/impeccable` yazdığınızda listeyi görebilirsiniz. Her komutun ayrı bir sayfası vardır: [impeccable.style/docs](https://impeccable.style/docs).

Codex'te `/skills` menüsünü açın veya slash komutu yerine `$impeccable` yazın.

### Canlı mod

`/impeccable live` çalışan geliştirme sunucunuzu bir katmanla açar. Bir öğe seçin, bir yön belirleyin ve Impeccable varyantları yerinde değiştirir. Birini kabul ettiğinizde, değişiklik kaynak koduna geri yazılır. Özelleştirilmiş görsel yönleri bulmak için katalogdan birden fazla seçenek sunar.

Canlı mod yalnızca yerel bir checkout üzerinde değişiklik yapar; bunu yayımlanmış bir siteye doğrudan enjekte etmeyin veya çalışması için bir production CSP'yi zayıflatmayın. Metin düzenlemelerini uygulamak, `package.json` içindeki isteğe bağlı `impeccable:manual-edit-review` betiğini çalıştırır; bu betik ekranı açarsa elle inceleme yapın.

Apply, yalnızca canlı modu çalıştıran chat agent'a hazırlanmış metin değişikliklerini gönderir; kendi başına bir agent CLI başlatmaz. Polling yapan canlı oturum yoksa Apply durur ve chat agent'ınızda canlı modu başlatmanızı ister.

## Algılayıcıyı çalıştırmanın üç yolu

**Agent'ınızın içinde.** Tasarım hook'u, agent'ınızın düzenlediği her UI dosyasını tarar ve agent işi bitmiş saymadan önce bulguları geri verir. Çoğu klişe burada yakalanır: hook olmadan, algılayıcı yalnızca terminalde veya tarayıcıda çalıştığında görünür.

**CI veya terminalde.** CLI'nin agent'a ihtiyacı yoktur:

```bash
npx impeccable detect src/                   # bir dizini tarar
npx impeccable detect https://example.com    # render edilmiş bir sayfayı tarar (kurulu Chrome veya Edge'i kullanır)
npx impeccable detect --json .               # makine okunabilir çıktı
npx impeccable detect --github src/          # GitHub Actions açıklamaları
npx impeccable detect --sarif src/           # kod taraması için SARIF 2.1.0
npx impeccable detect --list-rules           # kimliği ve açıklamasıyla tüm kurallar
npx impeccable detect --report-unused-ignores src/  # hiçbir şeyi geçersiz kılmayan satır içi yoksayımlar
```

GitHub code scanning bu uyarıları pull request üzerinde tutar, inceleyenlerin bunları reddetmesini sağlar ve yalnızca o PR'de yeni olan bulgularda hata verir. `--github` tek bir Actions çalışmasını açıklamalarla işaretler; `--sarif`, ilgili uyarıları GitHub code scanning'e gönderir.

```yaml
permissions:
  contents: read
  security-events: write
steps:
  - uses: actions/checkout@v4
  - run: npx impeccable detect --sarif src/ > impeccable.sarif || test $? -eq 2
  - uses: github/codeql-action/upload-sarif@v3
    with:
      sarif_file: impeccable.sarif
      category: impeccable
```

Çıkış kodu `2` (bulgu bulundu) olsa bile log yüklenir; çıkış kodu `1` (bir hedef taranamadı) adımı başarısız kılar ve yazdığı log `executionSuccessful: false` olduğundan temiz tarama olarak okunmaz.

JSX ve TSX gibi kaynak dosyalar yalnızca kalıp kurallarını alır. Düşük kontrast ve küçük metin gibi render edilmiş sayfa gerektiren kurallar yalnızca URL tarandığında çalışır; bu nedenle CLI'yi geliştirme sunucunuza da yönlendirin: `npx impeccable detect http://localhost:3000`.

Çıkış kodu `2` bulgu bulunduğunu, `1` ise hedefin taranamadığını ifade eder. Marka yazı tipini her yerde izin vermek için `npx impeccable ignores add-value overused-font Inter --reason "Marka yazı tipi"` komutunu çalıştırın. Belirli bir dosya satırını silmek veya geçersiz kılmak için satır içi yorumlar kullanın; ayrıntılar için `npx impeccable ignores --help` komutuna bakın.

**Tarayıcınızda.** [Chrome uzantısı](https://chromewebstore.google.com/detail/impeccable/bdkgmiklpdmaojlpflclinlofgjfpabf), bulguları sizin veya başkalarının canlı sayfalarında katman olarak gösterir. Uzantıya giriş, API anahtarı veya depolama hesabı gerekmemektedir.

## Kurulum

```bash
npx impeccable install
```

Kurulum, kodlama araçlarınızı algılar, bu proje için mi yoksa genel olarak mı kurulacağını sorar ve aracınız destekliyorsa tasarım hook'u sunar. Hook'u kabul edin. Daha sonra aracınızı yeniden yükleyin. `npx impeccable update`, kurulan dosyaları güncel tutar.

Üç araç, hook çalışmadan önce bir ek adım ister. Codex'te `/hooks` bölümünü açıp proje hook'unu onaylayın (hook'u değiştiren güncellemeden sonra bunu tekrar yapın). Grok Build'de `/hooks-trust` komutunu çalıştırın veya hook komutlarının güvenilirliğini onaylamak için `--trust` seçeneğiyle başlatın. Cursor'da hook yapılandırmasını tek seferlik bir güvenli uygulama hareketi olarak açıp onaylayın.

Node yalnızca `npx` için gereklidir. Skill'in kendisi, yanında gelen veya bir kez `~/.impeccable/bin/` dizinine indirilen bağımsız bir engine ikili dosyasıyla çalışır.

<details>
<summary><b>Claude Code, Copilot ve Grok eklentileri</b></summary>

**Claude Code:** `/plugin marketplace add pbakaus/impeccable`, ardından `/plugin` bölümünü açıp Impeccable'ı kurun.

**VS Code'daki GitHub Copilot:** [Visual Studio Marketplace'ten Impeccable'ı](https://marketplace.visualstudio.com/items?itemName=renaissance-geek.impeccable) kurun veya `code --install-extension renaissance-geek.impeccable` komutunu çalıştırın.

**Grok Build:** `grok plugin install pbakaus/impeccable#plugin --trust` skill'i, agent'ları ve hook'u kurar.

</details>

<details>
<summary><b>Git alt modülü (ekibin tamamı için sabitlenmiş sürüm)</b></summary>

```bash
git submodule add https://github.com/pbakaus/impeccable vendor/impeccable
npx impeccable link --source=vendor/impeccable --providers=claude,cursor
```

`.gitmodules`, alt modülü ve oluşturulan bağlantıları commit edin. Ekip arkadaşları `git submodule update --init --recursive` komutunu çalıştırır. Güncellemek için `git submodule update --remote vendor/impeccable` çalıştırın, ardından `link` komutunu yeniden çalıştırın.

</details>

<details>
<summary><b>Elle kopyalama, Node gerekmez</b></summary>

Aracınız için ZIP dosyasını [impeccable.style](https://impeccable.style) adresinden indirin veya bu repoyu clone edin: her aracın derlenmiş sürümü repanın kökünde commit edilmiştir. Aşağıdaki klasörden `skills/impeccable` klasörünü hedefinizdeki uygun konuma kopyalayın:

| Araç | Repo klasörü | Genel skills klasörü |
|---|---|---|
| Claude Code | `.claude/` | `~/.claude/skills/` |
| Cursor | `.cursor/` | |
| Codex CLI, Replit Agent | `.agents/` | `~/.agents/skills/` |
| Devin | `.devin/` | `${XDG_CONFIG_HOME:-$HOME/.config}/devin/skills/` |
| GitHub Copilot | `.github/` | |
| Gemini CLI | `.gemini/` | |
| Google Antigravity | `.agent/` | `~/.gemini/config/skills/` |
| OpenCode | `.opencode/` | |
| Grok Build | `.grok/` | `~/.grok/skills/` |
| Hermes Agent | `.hermes/` | `${HERMES_HOME:-$HOME/.hermes}/skills/` |
| DeepSeek Harness | `.dsh/` | `${DSH_HOME:-$HOME/.dsh}/skills/` |
| Pi | `.pi/` | |
| Qoder | `.qoder/` | `~/.qoder/skills/` |
| Rovo Dev | `.rovodev/` | `~/.rovodev/skills/` |
| Mistral Vibe | `.vibe/` | `~/.vibe/skills/` |
| Trae | `.trae/` | `~/.trae/skills/` |
| Trae China | `.trae-cn/` | `~/.trae-cn/skills/` |
| Muse | `workspace/` | `~/workspace/custom-skills/` |

Örneğin: `mkdir -p your-project/.claude/skills && cp -r .claude/skills/impeccable your-project/.claude/skills/`.

Notlar:
- Elle kopyalama tasarım hook'unu ve alt agent'ları atlar. Bunları almak için `npx impeccable install` komutunu çalıştırın; bu komut her aracın hook'unu doğru skill yoluna yazar.
- OpenCode ayrıca `/impeccable` komutunu sağlayacak `.opencode/commands/impeccable.md` dosyasının projenizin `.opencode/commands/` dizinine kopyalanmasını gerektirir.
- Hermes, proje yerel skill'lere bir kez güvenmenizi ister: proje kökünde `hermes skills trust` komutunu çalıştırın. Genel kurulumlarda güven adımı gerekmez.
- Cursor ve Gemini CLI'da Agent Skills özelliğinin ayarlardan etkinleştirilmesi gerekebilir. Ayrıntılar için [Cursor](https://cursor.com/docs/context/skills) ve [Gemini CLI](https://geminicli.com/docs/cli/skills/) skill belgelerine bakın.
- Kopyalamadan sonra Trae'yi yeniden başlatın.
- `impeccable install` ve `update`, yalnızca `DSH_HOME` ana dizininiz altında olduğunda DeepSeek Harness genel kopyasını yönetir.
- Muse yalnızca kullanıcı kapsamındadır: `workspace/custom-skills/impeccable` dosyasını `~/workspace/custom-skills/` dizinine kopyalayın. Consumer Muse, kurulum araçlarının üreteceği yerel yaşam döngüsü hook'ları veya alt agent dosyaları sunmaz; bu nedenle hook ve alt agent özellikleri bu kurulum yönteminde kullanılamaz.

</details>

## Proje dosyaları ve git

Impeccable, çalışma dosyalarını `.impeccable/` altında oluşturur. Bunlardan bazıları paylaşılan proje çıktılarıdır ve repoda tutulmalıdır: `config.json`, `live/config.json`, `design.json`, `surfaces/*.md` ve `critique/ignore.md`. Diğer dosyaların çoğu otomatik olarak üretilir ve commit edilmemelidir.

<details>
<summary><b><code>.gitignore</code> satırlarını kopyalayın</b></summary>

```gitignore
# impeccable-ignore-start
# Geçici çıktı, çalışma zamanı durumu ve geliştiriciye özel geçersiz kılmalar.
# **/ ön eki .impeccable'ı hem depo kökünde hem de iç içe çalışma alanlarında kapsar.
# Paylaşılan çıktıların takibi sürdürülmelidir: config.json, live/config.json,
# design.json, surfaces/*.md, critique/ignore.md.
**/.impeccable/config.local.json
**/.impeccable/hook.cache.json
**/.impeccable/hook.pending.json
**/.impeccable/*.png
**/.impeccable/review/
**/.impeccable/questions/
**/.impeccable/live/server.json
**/.impeccable/live/sessions/
**/.impeccable/live/previews/
**/.impeccable/live/annotations/
**/.impeccable/live/cache/
**/.impeccable/live/manual-edit-apply-transaction.json
**/.impeccable/live/manual-edit-events.jsonl
**/.impeccable/live/manual-edit-evidence/
**/.impeccable/live/pending-manual-edits.json
**/.impeccable/live/deferred-svelte-component-accepts.json
**/.impeccable/live/*.png
# impeccable-ignore-end
```

</details>

Karar turu durumunu tutan klasörler (`.impeccable/questions/`, `.impeccable/mocks/worlds/`) kendilerini ignore eder. Daha önce commit edilmiş bir dosyanın takip durumunu `.gitignore` kaldırmaz; dosya hâlihazırda commit edilmişse `git rm --cached <dosya>` komutunu çalıştırın.

## Bilmeniz gerekenler

**Derleme yolu.** Yeni açılış sayfaları ve vitrin yüzeyleri için Impeccable önce yüksek sadakatli bir comp üretebilir, ardından ona göre geliştirme yapabilir (daha güçlü, daha yavaş) veya doğrudan kodla oluşturabilir (daha yalın, daha hızlı). Uygulama Ekranları ve bileşenler için doğrudan yol varsayılandır.

**Native uygulamalar.** `PRODUCT.md` içinde `## Platform` alanını `ios`, `android` veya `adaptive` (her OS'i takip eden tek bir Flutter veya React Native kod tabanı) olarak ayarlayın; tasarım komutları Apple'ın HIG veya Material 3 kurallarından yararlansın.

**Hook'lar model onayı dışında çalışır.** Claude Code'da kurulu komut hook'ları, modelin kendi komutlarını reddettiğinizde bile çalışır; bu nedenle ilk düzenleme engine'i indirebilir. Kurulumdan önce hook'ları inceleyin ve bilinçli olarak kabul edin.

**Bir sorun mi var?** `/impeccable doctor` eski bağlam dosyalarını, kullanılmayan ayarları ve bozuk hook'ları bulur. [Kurulum sorunlarını düzeltin](https://impeccable.style/docs/doctor).

**Telemetri.** Yeni bir tasarım başladığında skill, impeccable.style kataloğundan görsel yönler kümesi alır. Telemetri açıkken ayrıca hangi yönlerin gösterildiğini ve hangilerinin seçildiğini anonim olarak kaydeder. Telemetri varsayılan olarak açıktır, ancak `npx impeccable telemetry --off` komutuyla devre dışı bırakılabilir.

## Topluluk

- Sorular ve fikirler için [Issues](https://github.com/pbakaus/impeccable/issues). Bu repoya dışarıdan katkı önce bir issue ile başlar; bkz. [DEVELOP.md](docs/DEVELOP.md).
- [Değişiklik günlüğü](https://impeccable.style/changelog).
- Sürüm notları ve yeni kurallar için [@pbakaus](https://x.com/pbakaus) hesabını takip edin.

## Sponsorlar

[![Namespace tarafından desteklenen CI](https://namespace.so/oss/badge.svg)](https://namespace.so/github-actions/?utm_source=oss&utm_campaign=impeccable)

Namespace'a hızlı Linux ve Windows runner'larıyla CI'ı desteklediği için teşekkür ederiz.

## Lisans

Apache 2.0. Bkz. [LICENSE](LICENSE). Impeccable, Anthropic'in [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) skill'inden türetilmiştir.

---

Oluşturan: [Paul Bakaus](https://www.paulbakaus.com)
