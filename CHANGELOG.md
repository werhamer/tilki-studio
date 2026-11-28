# Değişiklik günlüğü

## 0.1.8

- **Geliştirme: Kısa mikrofon kopmaları artık duyulmuyor (Bandicam/OBS yaklaşımı).** USB ses aygıtı ya da sürücü 120 ms'ye kadar veri kaçırırsa boşluk sessizlik olarak kalmaz; kopmadan hemen önceki 20 ms ileri-geri okunarak sönümlenen bir dolguyla örtülür ve yeni sese 4 ms çapraz geçişle bağlanır (tık/çıt yok). Bu kısa kopmalar kırmızı uyarı göstermez, yalnızca tanı günlüğüne `örtülenKopma` olarak yazılır; uyarı daha uzun, gerçekten duyulacak kayıplar için kalır.
- **Geliştirme: Tilki Studio'nun ses servisi, sekme ve GPU süreçleri yüksek önceliğe alınır.** Bilgisayar render/yapay zekâ/oyunla yoğunken mikrofon verisinin sıra beklemesi azalır (yük testinde ses gecikmesi 10–32 ms'den 0–6 ms'ye indi). Yönetici izni gerekmez.

- **Düzeltme: "SES KAYDINDA KESİNTİ VAR! 40–46 ms" uyarısının ve kayıttaki o kısa sessizliğin asıl sebebi giderildi.** Ses kaybolmuyordu: USB mikrofonun saati bilgisayar saatinden ~150–200 ppm farklı çalıştığı için zaman damgası ile örnek sayısı arasındaki fark birikiyor, 40 ms'ye ulaşınca karıştırıcı araya kendisi sessizlik yazıp alarm veriyordu (günlüklerde `enBüyükTsSıçraması=1ms` iken `boşluk=40ms`). Artık bu kayma, duyulamayacak kadar küçük (en fazla %0,08) bir hız düzeltmesiyle sürekli eritilir; ses-görüntü senkronu korunur, araya sessizlik girmez. Uyarı yalnızca gerçek veri kaybında (tek seferde >30 ms zaman damgası sıçraması) çıkar. Yeniden örnekleyici doğrusal yerine 4 noktalı kübik aradeğerlemeye geçti (tizler yumuşamaz). Tanı günlüğüne `saatKayması` ve `düzeltilenParça` eklendi.

- **Düzeltme: "Sadece ses" modundan "Görüntü + ses" moduna geçince videonun 320×180 çözünürlükte ve 1 fps olarak kaydedilmesi giderildi.** Chromium masaüstü yakalayıcısı aynı kaynak kimliği açıkken yeni `getUserMedia` çağrıldığında eski 320×180 @ 1 fps yakalayıcıyı yeniden kullanıyordu; aynı durum kare hızı (30 → 60 → 120 fps) değişiminde de yaşanabiliyordu. Artık yeni akış açılmadan önce eski akış ve okuyucuları tamamen kapatılır, ekran kaynaklarında tam çözünürlük zorunlu kılınır ve kayıt başlamadan önce aktif akışın mod/çözünürlük doğrulaması yapılır.
- **Düzeltme: Sadece ses modunda sahte 320×180 video akışının arayüz boyutunu bozması ve arka planda GPU kodlayıcı çökmesi (`exitCode 34`) önlendi.** Sadece ses modunda ekran yakalama kareleri artık kayıt motoruna aktarılmaz, Kaynak kartında ekranın gerçek çözünürlüğü gösterilir ve boşta gereksiz donanım `VideoEncoder` oturumu açılıp kapatılmaz.
- **Düzeltme: Ölçekli kayıtlarda (ör. 1080p ekranda 720p kayıt) hareketsiz masaüstünde ilk karelerin siyah çıkabilmesi ve kaynak yeni açıldığında ilk kare gelmeden oturumun eski boyutta kilitlenmesi önlendi.**
- **Geliştirme: H.264 seviye seçimi ve bit hızı eğrisi iyileştirildi.** ITU-T H.264 seviye eşikleri küçük pencerelerden 4K120'ye kadar tam uyumlu hale getirildi; 30 fps ekran kayıtlarında küçük arayüz yazılarının daha keskin çıkması için kare başına bit bütçesi iyileştirildi.

## 0.1.7

- **Düzeltme: GPU süreci çöktüğünde (exitCode 34) kayıt bölünmüyor.** Windows'ta GPU sürecinde
  çalışan AAC ve donanım H.264/HEVC kodlayıcılar öldüğünde karıştırıcıdaki 6 saniyelik ses
  tamponu ve Annex B anahtar kare yapısı sayesinde kodlayıcılar **aynı dosya içinde** canlı
  yenilenir (GPU yeniden kalkamazsa video otomatik CPU kodlayıcıya geçer); ses tek örnek bile
  kaybetmez.
- **Kayıt öncesi 3.2 sn otomatik ses sağlığı kontrolü:** Kayda basıldığında mikrofonun gerçek
  zamanlı örnek akışı, zaman damgası sürekliliği, RNNoise hazırlığı ve ses kodlayıcı canlı
  ölçülür; sorun varsa bozuk kayıt üretmek yerine nedenini ve çözüm adımlarını gösterir.
- **Kayıt sırasında anlık örnek hızı ve kesinti koruması:** Mikrofon zaman damgası sıçraması
  (>45 ms), veri durması (>400 ms) veya 2 sn'lik pencerede düşük örnek hızı (<%95) anında büyük
  kırmızı uyarı ve bildirim üretir. Windows sistem sesinin (WASAPI loopback) sessizken paket
  göndermemesi yanlış alarm üretmez.
- **Faz-sürekli yeniden örnekleme ve tavan koruması:** 44,1 kHz -> 48 kHz dönüşümündeki parça
  sınırı faz kayması giderildi; yüksek kazançta (>%100) dijital kırpılma (cızırtı) önlendi.
- **3 düğümlü tanı günlüğü ve güç koruması:** Yakalama, karıştırıcı ve kodlayıcı düğümleri
  ayrı ayrı gerçek saatle karşılaştırılır; kayıt sırasında Windows güç kısıtlaması engellenir.

## 0.1.6

- **Düzeltme: kayıtlarda sesin ~%35'i kayboluyordu (her ~0.43 sn'de ~0.17 sn boşluk).**
  Kayıt sesi bir Web Audio karıştırıcısının çıktısından alınıyordu; o karıştırıcının saati
  (varsayılan hoparlör çıkışı) gerçek kullanımda aksayınca gerçek zamanın ~%65'i kadar ses
  üretiyordu. Artık kayıt sesi Web Audio'dan hiç geçmiyor: mikrofon ve sistem sesi doğrudan
  yakalanıyor, yakalandıkları ana göre konumlanıp kayıt motorunda karıştırılıyor; ses düzeyleri
  ve Güçlü gürültü engelleme (RNNoise) de orada uygulanıyor. Web Audio yalnızca seviye
  göstergeleri için kaldı.
- Bir ses kaynağı susarsa (ör. sistem sesi gelmiyor) öbürü beklemeden kaydedilir; açık
  mikrofondan veri kesilirse ya da yakalamada kopma olursa kırmızı uyarı çıkar.
- Görüntülü kayıtta duraklatma anındaki ses boşluğu 130 ms'den ~60 ms'ye indi.

## 0.1.5

- **Bilinen sorun (araştırılıyor):** bazı oturumlarda ses karıştırıcısı gerçek zamanın ~%65'i
  kadar ses üretiyor ve kayıtta her ~0.43 sn'de ~0.17 sn'lik boşluk oluşuyor. Bu sürüm bunu
  kayıt sırasında anında algılayıp uyarıyor; kalıcı çözüm (karıştırıcıdan bağımsız kayıt) sonraki sürümde.
- **Kayıtta ses kesintisi uyarısı:** sesde boşluk algılanırsa sahnenin üstünde kırmızı
  "SES KAYDINDA KESİNTİ VAR!" uyarısı ve Windows bildirimi çıkar; bozuk kayıt sessizce alınmaz.
  Karıştırıcının hızı da 10 sn'de bir denetlenir.
- Sadece ses modunda önizleme hiç çizilmiyor, buzlu cam efekti kaldırıldı.
- **Sadece ses modu ekran kartından bağımsız.** Bu modda ekran yakalama yalnızca sistem sesi
  için açık tutuluyor ve 1 fps / 320×180'e iniyor (önceden 120 fps tam çözünürlük akıyordu).
  Ses Opus ile işlemcide kodlanıyor; Windows'ta AAC ekran kartı sürecinde çalıştığı için o süreç
  çökünce kayıt "Encoding error" ile bölünüyordu.
- **Tanı günlüğü:** kayıt sırasında 10 saniyede bir her ses izi için gelen ses süresi,
  yeniden hizalama, eklenen boşluk ve gecikme günlüğe yazılır; kayıp olursa nedeni görülür.

## 0.1.4

- **Düzeltme: sadece ses kayıtlarında sesin bir kısmı kayboluyordu.** Kayıt motoru takıldığında
  (örneğin ekran kartı süreci çöktükten sonra, yüksek kare hızında) ses parçaları küçük bir
  tampondan taşıp atılıyor, kalanlar da gecikmeli geldiği için araya boşluk konuyordu
  (bir kayıtta sesin ~%34'ü). Artık ses tamponu ~5 saniye, zamanlama parçanın yakalandığı ana
  göre yapılıyor ve sadece ses modunda önizleme hiç çizilmiyor. Takılma testinde kayıp %0.
- **Düzeltme: 320 kbps seçilince ses Opus'a geçiyordu.** Windows'un AAC kodlayıcısı en fazla
  192 kbps destekliyor; artık 192 kbps AAC kullanılıyor (Opus'lu .m4a bazı kurgu programlarında açılmıyordu).
- Mikrofon açılınca uygulanan ayarlar (gürültü / yankı engelleme) günlüğe yazılıyor.
- Sadece ses modunda yanlışlıkla çıkan "Donanım kodlayıcı bulunamadı" uyarısı kaldırıldı.

## 0.1.3

- **Düzeltme: küçültülmüş pencereler kaynak listesinde çıkmıyordu.** Pencere sekmesi,
  pencereler açık olsa bile simge durumundaysa "Gösterilecek bir şey yok" diyordu. Artık
  küçültülmüş pencereler de listelenir; seçilince pencere açılır ve yakalanır.
- **Yeni: Güçlü gürültü engelleme.** Mikrofon için Kapalı / Normal / Güçlü seçimi. Güçlü
  seviye RNNoise (wasm) kullanır; testte uğultu ~48 dB bastırıldı, konuşma düzeyi değişmedi.
  İsteğe bağlı yankı engelleme eklendi.
- **Yeni: Sadece ses kaydı.** Ses kartındaki "Kayıt türü"nden görüntüsüz kayıt seçilebilir;
  mikrofon (ve istenirse sistem sesi) ayrı ses düzeyleriyle `.m4a` dosyasına yazılır.
  Duraklat / sürdür, ayrı ses kanalları ve kütüphanede oynatma desteklenir.
- **Lisans GPL-3.0 oldu** (0.1.2 ve öncesi MIT). "Tilki Studio" adı ve tilki logosu için
  [TRADEMARKS.md](TRADEMARKS.md) eklendi. Hakkında bölümünde Siber Tilki kanal bağlantısı var.
- **Düzeltme: hata çıkınca kayıt siliniyordu.** Kayıt sırasında yazma ya da kodlayıcı hatası
  olursa dosyanın tamamı siliniyordu. Artık o ana kadarki kısım korunuyor ve haber veriliyor.
- **Kodlayıcı hatasında kayıt durup kalmıyor:** yeni bir dosyada kendiliğinden sürüyor
  (10 dakikada en fazla 3 kez).
- **İzin ve klasör kontrolü:** ilk açılışta (ve Ayarlar > Genel > Kontrol et ile) ekran,
  mikrofon ve kayıt klasörü kontrol edilir. Windows Güvenliği'nin "Denetimli klasör erişimi"
  yazmayı engellerse ya da Windows mikrofonu kapatırsa ne yapılacağı ve ilgili ayarı açan
  düğme gösterilir. Eskiden yalnızca "EPERM" gibi anlaşılmaz bir hata çıkıyordu.
- **Mikrofon koparsa** (USB çıktı, sürücü sıfırlandı) uyarı + bildirim çıkar, mikrofon 3
  saniyede bir yeniden bağlanmaya çalışılır. Seçili mikrofon yoksa varsayılana geçildiği söylenir.
- **Ekran yakalaması kayıt ortasında koparsa** aynı ekran kendiliğinden yeniden yakalanır.
- **Disk alanı:** 1 GB'tan az boş yer varsa kayıt başlamaz; kayıt sırasında 3 GB altında uyarı,
  600 MB altında kayıt dosya bozulmadan durdurulur.
- **Hata günlüğü:** `%APPDATA%\Tilki Studio\logs` altına yazılır (son 10 gün).
- Arayüz çökerse yarım kalan kayıt kapatılır ve korunur; yeniden açılınca haber verilir.

## 0.1.2

- **Düzeltme: kayıt "Başlatılıyor…" ekranında takılı kalabiliyordu.** Ekran kartı sürücüsü
  kodek sorgusuna yanıt vermediğinde uygulama sonsuza kadar bekliyordu. Artık her sorgu
  süreyle sınırlı; kayıt başlatılamazsa ne yapılacağını söyleyen bir uyarı çıkıyor.
- Arayüz süreci çökerse pencere donmuş kalmıyor, kendini yeniden yüklüyor.
- Kapanış yarım kalırsa arka planda penceresiz bir Tilki Studio kalmıyor; uygulama yeniden
  açıldığında pencere her zaman geliyor.

## 0.1.1

- **Kayıt anında başlıyor:** video kodlayıcı arka planda hazır bekler; kayıt tuşuna
  basınca kaydın başlaması ~2 saniyeden ~15 ms'ye indi.
- **Daha az işlemci kullanımı:** kayıt sırasında sürekli çalışan arayüz animasyonları
  kaldırıldı, ses göstergeleri seyrekleştirildi, önizleme 30 fps ile sınırlandı. Kamera ve
  ölçekleme yoksa ekran karesi doğrudan kodlayıcıya gider. 1080p60 kayıtta işlemci
  kullanımı yaklaşık yarıya indi.
- **Varsayılan kısayollar** `Alt+F9` / `F10` / `F11` / `F12` oldu; eskileri
  (`Ctrl+Shift+…`) editör ve tarayıcı kısayollarıyla çakışıyordu.
- **MKV:** dosyalara her zaman süre ve arama dizini yazılır. MKV ani kapanmaya zaten
  dayanıklı olduğu için "çökmeye dayanıklı kayıt" seçeneği artık yalnızca MP4'ü etkiler.
- Kayıt sürerken pencere kapatılınca dosya düzgünce kapatılır.
- Mikrofonu olmayan bilgisayarlarda her açılışta çıkan uyarı kaldırıldı.

## 0.1.0

İlk sürüm: ekran / pencere / bölge kaydı, donanım kodlama (H.264 / HEVC / AV1), sabit kare
hızı, sistem sesi + mikrofon, ayrı ses kanalları, kamera kutusu, anlık tekrar,
duraklat / sürdür, genel kısayollar, kayıt kütüphanesi, Türkçe ve İngilizce arayüz.
