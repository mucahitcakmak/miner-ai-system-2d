# Expedition_001 Sim — Durum + Log
> Kural: her değişiklikte bu dosya güncellenir (Durum + Log + Riskler).

## GÜNCEL DURUM (v0.4)
- Tek dosya: `index.html` (canvas, top-down, kütüphane yok).
- Birim: **stud**. 1 stud = 28 cm. Ekran ölçeği = `zoom` (px/stud), tekerlek/+/- ile 2.5–30.
- Harita modüler: `MODULES` dizisi (rect veya daire). Yürünebilir alan = modüllerin birleşimi.
- Çarpışma: oyuncu yarıçap 0.9 stud, 9 nokta testi, eksen ayrık kayma.
- Yaratık: The Breaker, normal kovalamaca AI var (ayrıntı aşağıda). Overdrive/Breach/Excavate yok.
- Çok oyunculu: otomatik oda (PeerJS 1.5.4), max 10, solo yedek. Ayrıntı aşağıda.
- Kimlik: herkesin 4 haneli ID'si var (P-xxxx). Kendin: beyaz halka + "▼ SEN" + mavi saç. Diğerleri: ID'den türeyen renk + etiket.
- Stamina: sağ üst buton, VARSAYILAN KAPALI. Açıkken 7 sn koşu, 1.4/s dolum, 0'a inince yorgun → 1.5 sn dolana kadar koşamaz. Kapalıyken sınırsız koşu.
- Kamera: varsayılan zoom 10 px/stud.

## Hareket sabitleri (oyundan)
| Mod | stud/s | cm/s | Tuş |
|---|---|---|---|
| Yürü | 8 | 224 | WASD/oklar |
| Koş | 8+14=22 | 616 | Shift |
| Koş ivmesi | 50 stud/s² | | |
| Kutu | 6.5 | 182 | B (toggle) |
| Eğil | 4 | 112 | C |
Not: yürüme/kutu/eğil ivmesi oyunda belirtilmedi → 200 stud/s² (neredeyse anlık) varsaydım.

## Yapı ölçüleri (oyundan)
Duvar/zemin/tavan 1 stud · koridor iç genişlik 13 · iç yükseklik 11 · mağara yükseklik 17.
Modül grid uzunlukları: 6/15/24/42/66.

## Yaratık — The Breaker (v0.4: sadece normal kovalamaca)
Kaynak: THE BREAKER Creature Design v2.0. Hızlar doküman oranlarıyla oyuncu koşusuna (22) ölçeklendi.

### Süre ↔ stud (mesafe = hız × süre)
| Parametre | Oran (oyuncu koşusu=1) | stud/s | cm/s |
|---|---|---|---|
| Breaker yürüyüş | 6/18 | 7.33 | 205 |
| Normal takip | 15/18 | 18.33 | 513 |
| Overdrive (henüz yok) | 30/18 | 36.67 | 1027 |
| Araştırma hızı | yürüyüş×1.5 | 11 | 308 |
- Overdrive 2–3 sn = 73–110 stud (doküman uzun koridor 70–120 ile uyumlu). Spine toplam 216 stud.
- Takip 18.33 < oyuncu koşu 22: koşan oyuncu her saniye 3.67 stud kazanır. Stamina AÇIK: 7 sn koşu = +25.7 stud, sonra yürüyüş 8 vs 18.33 → her sn 10.33 stud kapanır. Yakalanma süresi ≈ (başlangıç mesafe + 25.7) / 10.33 + 7 sn.
- Ses yarıçapı: eğil 6, yürü 20, koş 45 stud. Görüş 45 stud (LOS gerekli). Koş sesi 45 stud ≈ 2.5 sn yaratık yolu.
- Araştırma 6–10 sn × 11 stud/s = 66–110 stud menzil. Yakalama yarıçapı 2.6 stud.

### State machine (`STATES`)
| State | Durum |
|---|---|
| PATROL | var: cave/oda merkezleri arası, varışta 3–5 sn bekler |
| INVESTIGATE | var: duyduğu ses konumuna gider (6–10 sn), yeni ses süreyi sıfırlar, <12 stud ise CHASE |
| CHASE | var: yol 0.35 sn'de bir yenilenir, 2 sn hedefi kaybederse SEARCH |
| SEARCH | var: son bilinen konuma gider, 10–15 sn, sonra PATROL |
| CATCH | var: oyuncu spawn'a ışınlanır, stres −20, 1.5 sn bekler, 10 sn dikkatsiz kalır (doküman 40–60) |
| EXCAVATE, OVERDRIVE_*, BREACH_*, RECOVERY | YOK (TODO) |
Yetenek eklemek: `SKILLS` dizisine `{id, ready(C,I,t), start(C,I,t)}`; CHASE içinde `trySkills` çağrılıyor. Yeni state: `STATES`'e ekle.
Hareket: grid BFS (2 stud hücre, yarıçap 1.6) + yol düzleştirme. Dönüş hızı sınırlı (3.5 rad/s), keskin dönüşte yavaşlar.
Güvenli bölge: spawn odası (LoadingSpur_*): yaratık oradaki oyuncuyu hedeflemez/yakalamaz.

### AI Director (oyuncu başına stres 0–100, `DIR`)
Olaylar: yakın ses +5 (4 sn bekleme), görme +10 (6 sn), kovalamaya girme +20, kovalamada +1.5/sn, güvenli alanda −3/sn, tehlikesiz (>60 stud) −0.5/sn. Dokümandaki değerler.
Kullanım: ≥75 stres hedef ağırlığı 0.15 ve yeni araştırma tetiklemez (15 stud içindeyse istisna); 45–74 ağırlık 1; <45 ağırlık 1.6.
Gösterim: HUD'da kendi stresin (debug).

## Çok oyunculu (v0.4)
- Ayar yok. Açılışta `expsim-r1` odası denenir: boşsa host olur, doluysa o odaya bağlanır; 10 kişi dolunca (`full`) sıradaki odaya geçer (r2, r3 … r20).
- Host yaratığı simüle eder, oyuncu konumlarını ve yaratığı 15 Hz yayınlar (yıldız topoloji). Yakalama kararı host'ta.
- Host düşerse istemciler 0.3–1.8 sn içinde yeniden dener (biri yeni host olur, yaratık sıfırlanır).
- Ağ yok / PeerJS yüklenmedi / 7 sn bağlanamadı → solo mod (yaratık yerelde çalışır).
- R 4 sn basılı → herkes spawn'a döner, yaratık ve stresler sıfırlanır.

## Modül listesi (v0.2, stud; spine y-ekseni 0 merkez, x=0 SpineEntry başı)
| id | geometri |
|---|---|
| SpineEntry_001 | x0..24, 15 geniş |
| Spine_001..004 | 42'şer, x24..192 |
| SpineEnd_001 | x192..216 |
| Junction_001..005 | 15x15, x=24/66/108/150/192 (pitch 42) |
| Branch_001..005 | 15x24; 001,003,005 aşağı; 002,004 yukarı |
| Cave_D1/D3/D5, Cave_U2/U4 | KARE 44.1x44.5 (SmallMine) — v0.3 öncesi daireydi |
| LoopHall_Top / Bot | 40x15 (daire kenarları arası, türetildi) |
| LargeOreCavern_001 | 46.4x44.5, spine solunda, altı spine altıyla hizalı |
| LoadingSpur_001 + Annex | L şekli, görselden tahmin (68x12 + 31x11.5) |
Spawn oyuncu: (-105,-14) LoadingSpur ucu. Yaratık: Cave_D3 (108,53.75).

## VARSAYIMLAR (DOĞRULA)
1. Mağara = senin SmallMine ölçüsü (44.1x44.5) daire olarak.
2. Junction x konumları 42 pitch'e oturtuldu (görselde ~40 pitch).
3. LoopHall uzunluğu 40: Loop_001 (66) sığmadı, daireler 84 aralıklı.
4. Sol oda ölçüleri (LoadingSpur) tahmin; Flood/Large cavern 46.4x44.5 sol odalardan birine atandı.
5. Mağaralar kare yapıldı (kullanıcı isteği; takılma önleme). Halka koridorları (40) kare kenarlar arası.
6. LoopThroat (15x6) modeli yok; Branch doğrudan daireye bağlanıyor.

## RİSKLER
- Yaratık oyuncu konumlarına İSTEMCİ bildirimine güveniyor (hile mümkün, prototip için kabul).
- PeerJS public sinyal sunucusu: host'un kimliği ölünce birkaç saniye "dolu" görünebilir; istemci 5 sn sonra sıradaki odaya geçer, oyuncular farklı odalara dağılabilir.
- TURN yok: sıkı NAT/kurumsal ağlarda bağlantı kurulamaz → solo'ya düşer (oyuncular birbirini görmeyebilir).
- Sürümler arası uyumsuzluk: eski sürümü açık tutan biri aynı odaya girerse mesaj biçimi farklı olur. Test ederken herkes aynı sürümü kullansın.
- Host yaratığın tek sahibi; host gecikirse (yavaş cihaz) yaratık herkeste takılır.
- Ses algısı duvarlardan geçiyor (Öklid mesafe). Doküman "ses nerede duyulursa oraya gider" diyor; duvar sönümlemesi yok.
- Sayılar test hipotezi; hepsi `AI` ve `RATIO` sabitlerinde.
- Çok oyunculu güvenlik yok: istemci kendi konumunu bildirir (hile mümkün). Prototip için kabul; oyuna Roblox'ta zaten server otoritesi var.
- PeerJS ücretsiz public sinyal sunucusuna bağlı; bazı ağlarda (sıkı NAT/kurumsal) bağlantı kurulamaz (TURN yok). 3+ oyuncuda host kapanırsa oda biter.
- Kare mağaralar: koridor-mağara köşeleri artık dik; Studio'daki gerçek mağaralar yuvarlaksa görsel fark var (yürünebilir alan kare, takılma yok).
- GitHub Pages'te sayfa HTTPS; PeerJS çalışır. file:// ile açınca da çalışır ama online oda kurulamayabilir.
- Yaklaşık ölçüler → AI mesafe/hız ayarları (görüş, kovalama) oyuna taşınınca kayabilir. Gerçek konumları Studio'dan `execute_luau` ile çekip `MODULES` içine yaz.
- Sim koşma hissi Roblox fiziğiyle birebir değil (Humanoid ivmesi/sürtünme yok).

## LOG
- **v0.4** — Yaratık The Breaker: PATROL/INVESTIGATE/CHASE/SEARCH/CATCH, ses+görüş algısı, grid BFS yol bulma, süre↔stud oranları. Director stres sistemi. Yakalanan oyuncu spawn'a ışınlanır. Otomatik oda (max 10) + solo yedek, Kur/Katıl kaldırıldı. R 4 sn basılı = herkesi sıfırla (anlık respawn kaldırıldı). T = AI debug, HUD'da yaratık bilgisi.
- **v0.3** — Mağaralar daire→kare (köşe takılması bitti). Çok oyunculu (yerel sekme + PeerJS oda). Oyuncu kimliği (ID, SEN işareti, renk). Stamina (7 sn, sağ üst toggle, default kapalı). Varsayılan zoom 7→10. Repo yapısı: `index.html`, `README.md`, `LOG.md`.
- **v0.2** — HATA DÜZELTİLDİ: draw() içinde `sx/sy` çift tanımlıydı (SyntaxError) → script hiç çalışmadı, harita boştu. Harita gerçek modül ölçüleriyle (Spine 42, Branch 24, Junction 15, mağara 44.1x44.5) yeniden kuruldu. M = tüm harita.
- **v0.1** — İlk sürüm: modüler harita (16 modül), top-down kamera, yürü/koş/eğil/kutu, HUD (stud/s, cm/s, km/h), modül debug (G), respawn (R).

## SIRADAKİ
- EXCAVATE (bağımsız kazı), Overdrive, Breach (SKILLS/STATES'e eklenecek).
- Gerçek modül ölçülerini Studio'dan çek, haritayı hizala.
- Koridor 3 tip + junction modüllerini ayrı yap.
- Oyuncu isimleri, jumpscare, Journal.
- Her adımda bu dosyayı güncelle..
