# HeartByte Instagram gönderi günlüğü

Her haftalık çalıştırma buraya bir satır ekler. Son 4 haftanın konularını tekrarlama.

| Hafta | Reels | Kaydırmalı | Etkileşim / tek görsel | Durum |
|---|---|---|---|---|
| 1–5 Aralık 2026 (elle) | Teaser: yumurta çatlıyor, kabuk Bayt'ın başına düşüyor | "Bayt nedir?" (7 slayt) · "Hangi Bayt senin?" türler (8 slayt) | — | Teaser paylaşıldı 1 Ara. "Bayt nedir?" 5 Ara'da paylaşılıp 6 Ara'da Buğra tarafından kaldırıldı; oyun tasarımı değişikliği (ömür, evre süreleri, ilk gün) netleşince yeniden üretilip atılacak — 6. slayttaki "2–3 ay yaşar" ve 3. slayttaki saat bilgisi yeni kurala göre güncellenmeli. |
| 8–12 Aralık 2026 (7 Ara çalıştırması) | "Bir Bayt büyüyor": Aquo Damla → Dalgacık → Pınar → Gelgit, 13,5 sn, evre etiketleri "1.–4. evre" · `2026-12/bir-bayt-buyuyor/01.mp4` — **Paylaşıldı 8 Ara ~20:15, media id 18082183754447267** (20:00'de dosya depoda yoktu; Buğra yükleyince paylaşıldı) | "Hangi Bayt senin?" (8 slayt: kapak, 6 tür, son slayt "Seninki hangisi olsun?"; Mosso 72. gün ve Aero saatleri çıkarıldı) · `2026-12/hangi-bayt-senin/01–08.jpg` — **Paylaşıldı 10 Ara 20:00, media id 18136455031773146** | "Bayt'ına ne ad verirdin?" (örnek Bayt: Aquo, Damla) · `2026-12/ne-ad-verirdin/01.jpg` — **Paylaşıldı 12 Ara 19:30, media id 18124427018074574** | Paylaşıldı (3/3). Onay 7 Ara (Buğra "ok"); 8 Ara'da Buğra'nın isteğiyle DM çağrısı ve tüm hashtag'ler kaldırıldı. Dosyalar 8 Ara'da Buğra tarafından depoya yüklendi (commit fd1379a). |
| 15–19 Aralık 2026 (14 Ara çalıştırması; görev bildirimi 15 Ara'da ulaştı) | "Gökten bir sinyal": Xeno (Bip) sinyali yakalıyor, 12 sn · `2026-12/xeno-sinyal-v2/01.mp4` (kapak `kapak.jpg`) · önerilen 15 Ara 20:00 | "Haftanın türü: Pyro" (7 slayt: kapak, kim, açlık, banyo, oyun puanı +%50, 4 form Kıvılcım/Alev/Ejder/Pyro, "Pyro mu çıksın?") · `2026-12/haftanin-turu-pyro-v2/01–07.jpg` · önerilen 17 Ara 20:00 | "Hangisini seçerdin?": Piksel'in son formu Pixie / Mozaik / Çatlak · `2026-12/piksel-hangisi/01.jpg` · önerilen 19 Ara 19:30 | Onay bekliyor (2. sürüm). 1. sürüm eski form adları ve çizimlerle üretilmişti (Bıcık vb.); Buğra düzeltti, oyun deposundaki güncel ad ve çizimlerle yenilendi. Eski klasörler (`xeno-sinyal`, `haftanin-turu-pyro`, `bicik-hangisi`) silindi, hiç paylaşılmadı. Hashtag yok, DM çağrısı yok, dış fotoğraf yok. |

**Not (6 Aralık):** Oyunda büyük tasarım değişikliği planlanıyor (ömür/yaşlılık, evre süreleri ve kilitler, uzakta kalma dengesi, ilk gün akışı). Netleşene kadar ömür, evre süresi ve "kaç günde büyür" gibi mekanik iddialar içeren gönderi üretme; tür tanıtımı, piksel sanat, perde arkası ve etkileşim gönderileri serbest. "Bayt'ının bir günü" (saat/mekanik) bu yüzden ertelendi.

**Not (7 Aralık):** Zamanlanmış görev çalıştırmalarında `bugrakule/heartbyte-media` deposuna push yetkisi yok (proxy reddi). Yetki yoksa dosyaları zip olarak Buğra'ya gönder; GitHub'da Add file → Upload files ile `2026-12` klasörünü sürükleyerek yüklüyor. Kalıcı çözüm: claude.ai'de yeni sohbette depoyu ekletip zamanlanmış görevi orada yeniden oluşturmak.

**Not (8 Aralık):** Buğra'nın kararı: hiçbir gönderide hashtag kullanılmayacak.

**Not (13 Aralık):** Playbook ve günlük claude.ai projesinden bu depoya (`docs/`) taşındı; asıl kopya artık burası. Haftalık görev Claude Code oturumuna bağlı yeni zamanlanmış görevle çalışıyor ("HeartByte haftalık Instagram", pazartesi 09:30); eski "⚡HeartByte Media" görevi devre dışı. Bu oturumda push yetkisi var; 7 Aralık notundaki yetki sorunu bu kurulumda çözüldü.

**Not (15 Aralık):** Form adları ve çizimleri 13 Aralık'ta oyunda değişti (Bıcık → Piksel, Çıra → Kıvılcım, Blip → Bip, son formlardan biri tür adını taşıyor…). Ad ve çizim için her zaman `bugrakule/heartbyte-app` deposuna bak (playbook Bölüm 2 ve 5.1).
