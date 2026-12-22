# claude-skills

Claude Code için medya ve arayüz skill'leri: fotoğraf, video, müzik, Türkçe dış ses, uçtan uca Instagram Reels, "AI gibi görünmeyen" arayüz tasarımı ve bir projeyi birkaç AI ajanıyla yürüten orkestrasyon.
**Kendi hesaplarınızla** çalışır: `gemini-*` skill'leri Google AI Pro aboneliğinizi Chrome'da giriş yapılmış hesabınızdan kullanır, `local-tts` bilgisayarınızda çalışır, `elevenlabs-tts` sizin ElevenLabs anahtarınızı, `orchestration` ise `agy` ve `claude` komut satırı araçlarını kullanır. Ücretli API anahtarı gerekmez.

*English summary below.*

## Skill'ler

| Skill | Ne yapar | Nerede üretir |
|---|---|---|
| **gemini-image** | Fotoğraf, logo, kapak, poster üretir ve düzenler. Instagram/Story/YouTube boyutları, şeffaf PNG | Google Flow (Nano Banana Pro, 0 kredi), yedek: Gemini sohbet |
| **gemini-video** | 10 sn'lik AI video klipleri, fotoğraftan video, klip birleştirme. 5 saatlik kotayı takip eder | Gemini (Veo), yedek: Flow Video (kredi, onayla) |
| **gemini-music** | Şarkı, enstrümantal, fon müziği, jingle; Türkçe sözlü şarkılar | Google Flow Music (Lyria 3.5, şarkı başı ~5 kredi) |
| **local-tts** | **Ücretsiz** Türkçe dış ses + kelime zamanları (altyazı için). Anahtar/hesap yok, ekran kartı gerekmez. 3 seçilmiş ses: sıcak erkek anlatıcı, sakin olgun kadın, çok dilli erkek | Bilgisayarınızda: yazgı-tts-1 (Apache-2.0), Supertonic 3 (OpenRAIL-M), faster-whisper (MIT) |
| **elevenlabs-tts** | Türkçe dış ses + karakter karakter zaman damgası (altyazı için); genç kadın sesi veya daha duygulu okuma isteyenler için | ElevenLabs REST API (ücretsiz plan çalışır, anahtar gerekir) |
| **gemini-reels** | Baştan sona dikey video: senaryo → 9:16 görseller → Veo hareket → dış ses → müzik → montaj, kelime kelime altyazı, kapak, Instagram açıklaması | Yukarıdaki skill'ler + ffmpeg (dış ses varsayılan olarak ücretsiz local-tts) |
| **ui-design** | Şablon gibi durmayan arayüzler: tasarım tezi, "AI-slop" testi, gerçek tarayıcıda masaüstü/mobil kontrol, P0–P3 düzeltme | Claude'un tarayıcısı veya Claude in Chrome |
| **orchestration** | Bir projeyi birkaç AI ajanıyla yürütür: Claude lider olur (planlar, brief yazar, ölçer, hakemlik yapar, birleştirir; ürün kodu yazmaz), işi rollere dağıtır. Arka planda ajan başlatma + izleme, otomatik kalite kapısı, kota takibi ve yedek modele geçiş, görev grafiği, worktree yönetimi, merge treni, panel (dashboard). Tüm durum `orchestrator/*.md` dosyalarında, bağlam dolsa da kaybolmaz | agy CLI (Gemini Neon/Hydrogen/Carbon) + Claude Code CLI (Sonnet) + git |

Medya ve arayüz skill'leri eksik bilgi varsa önce **kısa sorular sorar** (kullanım yeri, stil, süre, ses…); "hızlıca" veya "direkt" derseniz soruları atlayabilir. Video üretmeden önce **onay ister** ("sormadan yap" derseniz istemeyebilir) ve sonucu teslim etmeden önce kontrol eder.

## Gereksinimler

- [Claude Code](https://claude.com/claude-code) (masaüstü uygulaması veya CLI)
- `gemini-*` skill'leri için **Claude in Chrome** eklentisi (Chrome'da Google hesabınız açık olmalı) ve **Google AI Pro** aboneliği (Gemini, Flow, Flow Music)
- **ffmpeg / ffprobe** PATH'te (video, ses ve montaj için)
- `local-tts` için **Python 3.11+** (ilk kullanımda ayrı bir ortama ~1,5 GB indirir: `skills\local-tts\scripts\setup.ps1`)
- İsteğe bağlı: ElevenLabs sesleri için **ElevenLabs API anahtarı** (ücretsiz plan yeterli)
- `orchestration` için **git**, **agy** (Google Antigravity CLI, giriş yapılmış) ve **claude** CLI PATH'te; agy'nin `~/.gemini/antigravity-cli/settings.json` dosyasında `"allowNonWorkspaceAccess": true`
- Windows + PowerShell üzerinde test edildi (komutlar PowerShell 5.1 uyumlu)

## Kurulum

```powershell
git clone https://github.com/MuhammedAkverdi/claude-skills.git
cd claude-skills
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

`install.ps1` skill'leri `%USERPROFILE%\.claude\skills\` klasörüne kopyalar. Aynı isimde bir skill varsa önce yedeğini alır (`skills-backup-<tarih>`). Güncellerken eski klasöre eklenmiş dosyalar (`gemini-video\usage-log.csv`, `elevenlabs-tts\.env`) yedekte kalır; gerekiyorsa yeni klasöre taşıyın. Sadece bazılarını kurmak için:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Only gemini-image,gemini-music
```

macOS / Linux: `mkdir -p ~/.claude/skills && cp -r skills/* ~/.claude/skills/`. Buralarda test edilmedi: PowerShell örneklerini kendi kabuğunuza uyarlamanız gerekir; `local-tts` kurulum betiği ve `orchestration` betikleri Windows için yazıldı.

**Ücretsiz yerel ses** (bir kez; Claude ilk dış seste kendisi de önerir):

```powershell
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\.claude\skills\local-tts\scripts\setup.ps1" -Warmup
```

**ElevenLabs anahtarı** (isteğe bağlı, bir kez, kendi PowerShell'inizde; yazdığınız görünmez):

```powershell
$k = Read-Host "ElevenLabs anahtari" -AsSecureString; [Environment]::SetEnvironmentVariable('ELEVENLABS_API_KEY',[Net.NetworkCredential]::new('',$k).Password,'User')
```

İsteğe bağlı: `~/.claude/CLAUDE.md` dosyanıza "fotoğraf gerekince gemini-image, video gerekince gemini-video kullan…" gibi kısa bir not eklerseniz Claude bu skill'leri kendiliğinden seçer.

## Kullanım örnekleri

- "Karadeniz'de sisli bir sabah fotoğrafı yap, story için" → `gemini-image`
- "Bu fotoğrafı drone çekimi gibi 10 sn'lik videoya çevir" → `gemini-video`
- "Kızım için Türkçe sözlü bir doğum günü şarkısı yap" → `gemini-music`
- "Bu metni sıcak bir erkek sesiyle seslendir" → `local-tts`
- "60 saniyelik bir çocuk masalı reels'i yap, kadın anlatıcı olsun" → `gemini-reels`
- "Kafem için landing page tasarla" → `ui-design`
- "Bu projede lider ol, işi ajanlara dağıt" → `orchestration`

## Güvenlik ve maliyet kuralları (skill'lerin içinde)

- Şifre, kart veya API anahtarı **asla** Claude tarafından yazılmaz; anahtar ortam değişkeninden (ya da skill klasöründeki `.env` dosyasından) okunur, hiçbir yere yazdırılmaz.
- Kredi harcayan her adım (Flow Video, müzik videosu, 4K yükseltme, kredi satın alma) **önce maliyet söylenip onay alınmadan** yapılmaz; plan yükseltme düğmelerine hiç basılmaz. Tek bir şarkı (~5 kredi) için, "hızlıca" veya "direkt" derseniz ayrıca onay sorulmayabilir.
- Medya skill'leri sizin adınıza hiçbir şey yayınlamaz; dosyalar size teslim edilir.
- `orchestration` farklıdır: ajanlar commit atabilir ve `git push` **varsayılan olarak serbesttir** (force-push yok). İstemiyorsanız proje başında yasaklayın. `main`'i ilerletmek ve tüm komutlara izin veren `-SkipPermissions` için onayınız istenir.

## Öğrenilmiş dersler

`gemini-reels/SKILL.md` içinde ilk testlerden çıkan kurallar var: anlatıcı sesinin müziğin en az 8 dB üstünde olması (ölçülerek), içeriğe uygun ses seçimi ve örnek dinletme, masallarda yavaş okuma, her sahnenin gerçek video olması, kelime kelime altyazı ve zamanlama doğrulaması, ortalanmış başlık.

---

## English summary

Media, UI and multi-agent orchestration skills for Claude Code. Everything runs on **your own accounts**: the `gemini-*` skills use Google AI Pro through your signed-in Chrome, `elevenlabs-tts` calls the ElevenLabs API with your key, and `local-tts` runs on your PC — no paid API keys.

- **gemini-image** — images in Google Flow (Nano Banana Pro, 0 credits), sizing for social formats, transparent PNG.
- **gemini-video** — Veo clips via Gemini, image-to-video, joining clips with ffmpeg, rolling 5-hour quota tracking.
- **gemini-music** — songs/instrumentals in Google Flow Music (Lyria 3.5).
- **local-tts** — free, offline Turkish narration on the CPU (yazgı-tts-1 + Supertonic 3, three listening-tested voices) with faster-whisper word timings in ElevenLabs' alignment format; the default narrator for Reels.
- **elevenlabs-tts** — optional ElevenLabs narration with character timestamps for exact subtitles.
- **gemini-reels** — end-to-end vertical Reels: script → 9:16 keyframes → Veo motion → voiceover → music → ffmpeg assembly with word-by-word subtitles, cover and caption.
- **ui-design** — anti-slop UI design with a two-pass design thesis and a real-browser desktop/mobile gate.
- **orchestration** — multi-agent project lead: Claude plans, briefs, measures, referees and merges while agy (Gemini) and Claude Code CLI agents do the work by role; background launcher + watcher, quality gate, quota ledger with fallback, task DAG scheduler, worktrees, merge train, dashboard; all state in `orchestrator/*.md`. Needs git, agy and the claude CLI.

Install: clone and run `install.ps1` (copies into `~/.claude/skills`, backs up existing ones). Requires Claude Code; the `gemini-*` skills need the Claude in Chrome extension and Google AI Pro; media work needs ffmpeg; the free local narration needs Python 3.11+ (an ElevenLabs key is optional). Tested on Windows/PowerShell.

Not affiliated with Google, ElevenLabs or Anthropic. Follow each service's terms and content policies. MIT licensed.
