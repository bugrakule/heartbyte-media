Kaynak: claude.ai HeartByte projesi; 13 Aralık 2026'dan itibaren asıl kopya bu dosyadır (`bugrakule/heartbyte-media` › `docs/`), güncellemeler burada yapılır. Görev, Claude Code oturumu session_01CfaHEp3bNyqspLUbhG4ykv'ye bağlı "HeartByte haftalık Instagram" zamanlanmış görevidir (her pazartesi 09:30, Europe/Istanbul).

# HeartByte · Haftalık Instagram içerik ajanı (playbook)

Bu belge, her pazartesi sabahı çalışan zamanlanmış görevin talimatıdır. Görev @heartbytegame için o haftanın 3 gönderisini hazırlar ve Buğra'ya bu sohbette gösterir. **Buğra açıkça "OK" demeden hiçbir şey paylaşılmaz.** Onay gelince Windsor.ai Instagram bağlantısıyla paylaşır (Bölüm 6).

## 0. Mevcut aşama (Buğra ya da Claude günceller)
- **Aşama:** KAPALI TEST. Play kapalı testi 5 Aralık 2026'da yayına girdi (Türkiye, e-posta listesi). Güncel sürüm **1.0.2 (kod 3)**, 7 Aralık 2026 (yeni giriş ekranı, bildirimler, müzik/efekt ses ayarı). 12 testçi × aralıksız 14 gün dolunca üretime başvurulacak. Herkese açık mağaza linki yok. Testçi toplamayı Buğra kendisi yürütüyor (7 Aralık kararı): ayrı testçi arama gönderisi/hikâyesi önerme.
- Aşamalar ve CTA (çağrı) kuralı:
  - `YAKINDA` / `KAPALI TEST HAZIRLIĞI` → CTA: "Takipte kal", "Bildirimleri aç". Tarih verme.
  - `KAPALI TEST` → CTA: "Android'de erken test etmek isteyen DM atsın (şimdilik Türkiye)". Test linkini gönderiye yazma. (8 Aralık: Buğra bu haftanın gönderilerinden DM çağrısını kaldırttı; kalıcı olup olmadığı sorulacak.)
  - `YAYINDA` → CTA: "Profildeki linkten indir". Play linki bio'da.
- Yayınlanmış içerikler (tekrarlama): teaser video (1 Aralık, yumurta çatlıyor). "Bayt nedir?" 5 Aralık'ta paylaşılıp 6 Aralık'ta kaldırıldı (yeniden üretilecek, bkz. günlük). 8–12 Aralık haftası için günlüğe bak. Kesin liste için önce Windsor `get_data` (connector `instagram`, alanlar media_id, media_type, timestamp, media_caption; `last_30dT`) ile son gönderilere bak (veri ~1 saat gecikmeli gelebilir).

## 1. Ses tonu ve kurallar
- Türkçe, samimi, kısa cümleler; 90'lar cep oyuncağı nostaljisi, retro, merak. Emoji az (gönderi başına en fazla 3).
- Hedef kitle 13+ ve yetişkin nostaljisi: **"çocuk", "çocuklar için", "minik bebek", "anne-baba" gibi çocuklara hitap eden ifadeler kullanma.** Oyundaki evre adı "Bebek" bilgi olarak geçebilir, pazarlama dili olarak değil.
- Gönderi metninde ve görsellerde başka markaların adını kullanma, karşılaştırma yapma (ör. "Tamagotchi gibi", Pokémon).
- Oyunda olmayan özellik vaat etme, tarih verme, fiyat söyleme (fiyat değişebilir).
- Bayt Türkçede her zaman **"Bayt"**; oyun adı **HeartByte**. "Ölmek" deme: Bayt "yolculuğa çıkar".
- Her gönderinin son satırı ya da son slaytı: "© 2026 Forkas" (görselde küçük) — açıklamada gerekmez.
- **Hashtag kullanma, hiçbir zaman (Buğra'nın kararı, 8 Aralık 2026; 5 Aralık'taki sabit hashtag setinin yerine geçer).** Açıklamada ve görselde `#` ile başlayan etiket olmasın.
- Başlıklar tek satırda dursun, alt satıra bölünmesin (gerekirse yazı boyutu küçülür).

## 2. Oyun bilgileri (doğruluk kaynağı)
Yalnızca bunları kullan; emin olmadığın bir kural yazma.
- 6 tür, tek yumurta. Türler ve çıkma şansı (nadirlik):
  - **Pixie** — %30, Sıradan. Dijital ve dengeli; kusursuz gün serisi daha hızlı çarpan verir. Formlar: Piksel → İmleç/Lag → Vektör/Ping → Pixie/Mozaik/Çatlak.
  - **Pyro** — %22, Seçkin. Ateş; çok acıkır, banyoyu sevmez, oyunlardan %50 fazla puan alır, aç kalırsa çabuk zayıflar. Formlar: Kıvılcım → Alev/Duman → Ejder/Kül → Pyro/Ocak/Yanık.
  - **Aquo** — %22, Seçkin. Su; neredeyse hiç gerginleşmez, banyoya bayılır, artığa çok hassas. Formlar: Damla → Kaynak/Buhar → Dalga/Kırağı → Aquo/Göl/Buzul.
  - **Mosso** — %15, Nadir. Toprak; her şey yavaş düşer, gündüz ışıkta keyiflidir, 72. günde yaşlanır (daha uzun yaşar), puanı biraz düşük. Formlar: Filiz → Dal/Kuru Dal → Kök/Diken → Mosso/Çiçek/Kaktüs.
  - **Aero** — %10, Destansı. Hava; 23:30'da yatar 09:00'da kalkar, oyunlarda süzülür ama çabuk sıkılır. Formlar: Bağ → Bulut/Yükleniyor → Sinyal/Fırtına → Aero/Rüzgâr/Kasırga.
  - **Xeno** — %1, Efsanevi. Uzaylı; meraklı, gökten gelen sinyali yakalarsan büyük ödül; puanı ×1.3. Formlar: Bip → Alıcı/Parazit → Uydu/Arıza → Xeno/Radar/Virüs.
  - Form adları 13 Aralık 2026'da değişti (oyun 1.0.8). **Doğruluk kaynağı oyun deposudur:** `bugrakule/heartbyte-app` › `src/i18n/strings.js` (`f_<kimlik>` Türkçe adlar, `spd_`/`tr_` tür açıklamaları) ve `src/data/catalog.js` (SPECIES). Her çalıştırmada bunlara bakıp bu listeyi doğrula; fark varsa depodakini kullan ve burayı güncelle. Son formlardan biri türle aynı adı taşır (ör. Pyro türünün son formu "Pyro"); metinde karıştırma.
- Her türün 8 formu var (6 tür, 48 form). Evreler: Bebek → Çocuk → Genç → Yetişkin → Yaşlı. Bakım iyiyse daha iyi forma dönüşür.
- **Bayt'ın kendi oyun saati var** (telefonun saati değil): yumurta çatladığında saat 08:00'dir. Uygulama açıkken 1 gerçek dakika = 1 oyun saati; kapalıyken oyun saati gerçek hızda akar. Bu saate göre (çoğu tür) 21:30 uyur, 07:00 uyanır; kahvaltı, öğle, akşam yemeği vakitleri var. **"Gerçek saatle yaşar" ya da "telefonunun saatine göre" deme.** "X saatte bir bakım yeter" gibi süre iddiası yazma.
- Göstergeler: Sağlık, Enerji, Uyku, Açlık, Neşe, Eğitim. Butonlar: Besle, Temizle, Banyo, İlaç, Eğitim, Oyna, Sohbet, Foto, Dolap, Işık.
- Mini oyunlar: Yakala, Ritim, Zıpla (jeton kazandırır, giriş ücreti jetonla).
- İyi bakılan Bayt 2–3 ay yaşar, sonra büyük yolculuğuna çıkar ve kalıcı bir miras bırakır; Efsaneler listesine girer. Uzun süre uzak kalınca bakımı yavaşlar; bakıcı hizmeti tatiller için.
- Sıralama: Yaşayanlar, Efsaneler, Rekorlar, Arkadaşlar. Arkadaş ekleme, davet kodu.
- Dolap: şapka, gözlük, takı, kıyafet, minik dostlar (premium görünüm eşyaları).
- Zorunlu reklam yok; isteğe bağlı kısa video ile jeton.
- "Artık" = Bayt'ın temizlenmesi gereken pisliği (emoji adı verme).
- (1.0.2 ile) Bir süre uğramazsan Bayt bildirimle haber verir; bildirim izni ilk açılışta sorulur. Müzik açık başlar; Ayarlar'da müzik ve efekt sesi ayrı ayarlanır. Bildirim sıklığı için süre yazma.

## 3. İçerik sütunları ve haftalık ritim
Her hafta 3 gönderi; sütunları döngüyle kullan, son 4 haftada işlenen konuyu tekrarlama (Gönderi günlüğüne bak).
1. **Salı — Reels (9:16, 8–15 sn):** piksel animasyon. Fikirler: form değişimi, gece ışık kapanınca uyuma, mini oyun anı, Xeno'nun sinyali, "yolculuğa çıkış" (duygusal ama yumuşak), "Bayt acıktı" sesi yok—metinle. **İstisna: "Rehber" serisi** (Buğra'nın isteği, Aralık 2026) 25–35 sn sürer. Gerçek oyun kaydı, tam ekran telefon, kırmızı düğmeye yakınlaşma, oyunun kendi müziği. Tema adı yazılmaz.
2. **Perşembe — Kaydırmalı (4:5, 5–8 slayt):** "Haftanın türü" (tek tür derinlemesine: huyu, formları, ipucu), "Nasıl oynanır" (bir mekanik: ışık-uyku, öğün vakitleri, eğitim), "Bilmediğin 5 şey".
3. **Cumartesi — Etkileşim (4:5 tek görsel ya da 2–3 slayt):** "Hangisini seçerdin?", "Bayt'ına ne ad verirdin?", 90'lar nostalji sorusu, perde arkası/geliştirme günlüğü (Forkas'ın küçük ekibi, piksel çizim süreci).
- Paylaşım saati önerisi: 19:00–21:00.

## 4. Görsel kimlik
- Arka plan düz **#182038**, üzerinde seyrek küçük beyaz piksel yıldızlar (kare, %50 opaklık).
- Vurgu kırmızısı **#ff4d5e** (piksel kalp: 7×6 ızgara `.rr.rr.` / `rrrrrrr` / `rrrrrrr` / `.rrrrr.` / `..rrr..` / `...r...`).
- LCD paneli: arka plan **#a9b394**, nokta deseni `radial-gradient(#a1ab8b 38%,transparent 40%)` 12px, 14px açık çerçeve #eef0f5, köşe 40px, karakterler LCD'de koyu (#1f2a1c) çizilir.
- Başlık fontu **Pixelify Sans** (dosya: `/mnt/skills/examples/canvas-design/canvas-fonts/PixelifySans-Medium.ttf`; weight 500 kullan, sahte kalın yapma). Gövde: Figtree yoksa Inter Display (`/usr/share/fonts/opentype/inter/`).
- Üst şerit: sol "♥ HEARTBYTE" (Pixelify), sağ slayt sayacı "2/7". Alt şerit: sol "@heartbytegame", sağ "Kaydır →" (son slaytta "© 2026 Forkas").
- Gönderi 1080×1350, Reels ve hikâye 1080×1920 (üst ve alt 250 px'e yazı koyma: Instagram arayüzü kapatır).

## 5. Üretim hattı (teknik)
Çalışma klasörü: `/tmp/ig/<YYYY-MM-DD>/`.

**5.1 Oyun çizimlerini al (her çalıştırmada yeniden):**
0. **Çizimler oyun deposundan alınır** (13 Aralık 2026'dan beri): `add_repo` (`bugrakule/heartbyte-app`, access `read`) + `git clone --depth 1` → `/home/user/heartbyte-app`. `src/sprites/sprites.js` içindeki `SPR` nesnesinden formun satırlarını oku: `#` = koyu (#1f2a1c), `r` = kırmızı (#a3202f), diğer karakterler şeffaf; satırları 16×16 tuvale alttan hizalı yerleştir (`src/ui/profile.js` › `paintPet` ile aynı kural). Prototip artifact'ı eski kalabilir; yalnızca vitrin ekran görüntüsü (adım 4) için kullan ve isim/çizim farkı varsa oyun deposunu esas al.
1. Prototip artifact'ı (yalnız adım 4 için): `read_artifact` ile slug `e959d66f-3595-4b4e-afb6-fc5d9969b357`. HTML'i `/tmp/ig/proto/index.html` olarak kaydet. (Belge büyükse parça parça oku ve birleştir; içeriği değiştirme.)
2. Playwright + `/usr/bin/google-chrome` ile `file:///tmp/ig/proto/index.html#debug` aç. `#debug` ile `window.__hb` açılır; içinde `paintPet(canvas, formAdı, true)` var.
3. (Eski yöntem, yalnız oyun deposuna erişilemezse) Her form için: `const cv=document.createElement('canvas'); __hb.paintPet(cv,'yildiz',true); cv.toDataURL()` → PNG kaydet. Büyütürken `image-rendering:pixelated` / PIL `NEAREST` kullan.
   Form kimlikleri (kod adları; ekranda görünen adlar Bölüm 2'de, kimlik ≠ ad: ör. `mesale` = Ejder, `ejder` = Pyro, `bicik` = Piksel): bit: bicik,pitir,citir,yildiz,pamuk,huysuz · pyro: cira,alev,mesale,ejder · aquo: damla,dalgacik,pinar,gelgit · mosso: filiz,fidan,agaccik,cinar · aero: esinti,pamukbulut,ruzgar,gokkusagi · xeno: blip,antenli,gezgin,elci (diğerleri için `__hb` ve oyun koduna bak).
4. Ekran görüntüsü gereken içerikte aynı sayfada vitrin kur: localStorage `hb.meta` içine account ve `tutorial:true` yaz, `__hb.newPet('Mochi')` ile yetişkin Bayt oluşturup `hb.pet`'e kaydet, yeniden yükle; `.toast{display:none}` enjekte et. (Bkz. 5 Aralık mağaza görselleri yöntemi.)

**5.2 Kaydırmalı / tek görsel:** HTML + CSS ile 1080×1350 sayfa üret (Bölüm 4), Playwright `screenshot` ile PNG al, sonra JPEG'e çevir (Bölüm 6). Fontu `@font-face` ile dosya yolundan yükle, `document.fonts.ready` bekle.

**5.3 Reels:** Sahneyi kare kare çiz (PIL ya da HTML'de `document.getAnimations()` ile zamanı ayarlayarak), 30 fps, ffmpeg: `-c:v libx264 -crf 18 -preset veryfast -pix_fmt yuv420p -movflags +faststart`. Ses ekleme (Buğra Instagram'da müzik ekleyebilir). Önce 3–4 kareyi tam boyutta çizip bak, sonra tek seferde render et.

**5.4 Kontrol:** Her görsele kendin bak: yazı taşması, kesik öğe, bulanık piksel, yanlış bilgi (Bölüm 2), yasak ifade (Bölüm 1), alt satıra bölünmüş başlık. Reels'ten 3 kare çıkarıp bak. Açıklamada hiç hashtag olmadığını kontrol et.

## 6. Teslim, onay ve paylaşım
**Medya barındırma:** Instagram görselleri herkese açık adresten çeker. Depo: GitHub `bugrakule/heartbyte-media` (public, GitHub Pages açık, main / root, Claude GitHub uygulaması yüklü).
- Oturuma ekle: `add_repo` (owner `bugrakule`, repo `heartbyte-media`, access `push`), sonra `git clone --depth 1` ile `/home/user/heartbyte-media`'ya klonla; klon zaten varsa `git pull --ff-only`. Bu oturumda push yetkisi var (13 Aralık'ta denendi). Push yine de reddedilirse dosyaları zip olarak Buğra'ya gönder, depoya o yüklesin.
- Dosyaları `YYYY-MM/<kisa-ad>/` altına koy. Görseller **JPEG** (PIL `convert('RGB')`, quality 92, ≤8 MB, 1080×1350), video MP4 (H.264, `+faststart`). Düzeltilmiş bir sürüm için yeni klasör aç (`<kisa-ad>-v2`), eski dosyanın üzerine yazma (önbellek).
- Commit + `git -c push.negotiate=true push origin main`. Herkese açık adres: `https://bugrakule.github.io/heartbyte-media/YYYY-MM/<kisa-ad>/01.jpg`. Pages yayını 1–2 dk sürer. Çalışma alanından github.io'ya erişim kapalı; paylaşımda Instagram adres hatası verirse 2 dk bekleyip bir kez yeniden dene.
- Medyayı onaydan önce yüklemek sorun değil (zaten yayınlanacak içerik); paylaşım yalnızca onayla olur.

**Gösterme ve onay:**
- Her gönderi için bir önizleme `SendUserFile` ile gönder (`status: proactive`): kaydırmalıda slaytları küçük boyutta yan yana gösteren tek JPEG, Reels'te MP4'ün kendisi.
- Bu oturumdaki mesajında: her gönderinin konusu, önerilen gün/saat, tam açıklama metni. Sonunda sor: "Hangilerini onaylıyorsun? 'OK' dersen önerilen saatte paylaşırım, 'şimdi' dersen hemen. Değişiklik istersen yaz."
- **Açık onay olmadan `execute_action` çağırma.** Sessizlik onay değildir. Değişiklik istenirse düzelt, tekrar göster, tekrar sor.

**Paylaşım (yalnızca onaydan sonra):**
- Windsor.ai for Social Media: connector `instagram`, account `17841480409906220` (@heartbytegame). Eylemler: `create_carousel_post` (image_urls, caption), `create_image_post`, `create_video_post` (Reels; share_to_feed true), `create_story`.
- API zamanlama yapmaz ve paylaşılmış açıklamayı değiştiremez. Onaylanan saat ileride ise bu oturuma `send_later` ile o saate hatırlatma kur (mesajda: hangi gönderi, adresler, açıklama metni, "Buğra onayladı, şimdi paylaş"). Hatırlatma gelince paylaş.
- Silme (`delete_media`) yalnızca Buğra o gönderinin silinmesini açıkça isterse; izin verilmezse Buğra'dan uygulamadan silmesini iste.
- Paylaşınca bu oturumda kısa bilgi ver (ne paylaşıldı, media id).

**Günlük:** depodaki `docs/instagram-gonderi-gunlugu.md` dosyasına hafta satırı ekle (Durum: "Onay bekliyor"); paylaşınca Durum'u "Paylaşıldı <tarih>" yap. Her güncellemeyi commit edip push et.
