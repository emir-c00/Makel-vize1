# MAK301 Sözel Özet

## Nasıl kullanılır

Bu özet, [Sözel Kitap](sozel/index.html)'taki 50 sorunun cevap iskeletini birer satıra indiriyor. Salı gecesi 00:15'te ve Çarşamba sabahı okunacak.

- Satırı oku, gözünü kapat, cevabın tamamını kafanda kur. Kuramadığın soruyu Sözel Kitap'ta o kartın kendisinden çalış.
- Kalın yazılanlar en çok tekrar edenler: önce onlar.
- Sınavda cevap kalıbı: tanım (bir cümle) → küçük bir şekil → madde madde artılar–eksiler ya da kontroller, her maddeye bir "çünkü" → bir kullanım örneği.
- Sayısal türetmelerin adım adım hâli [Sayısal Kitap](sayisal/index.html)'ın Sorular bölümünde.

## Genel ve yorulma

İki diyagram (Wöhler, Smith) ve iki liste (hasar hipotezleri, şekillendirme faktörleri) bu bölümün bütün puanı.

- **V2014G1-1 Hasar hipotezleri:** neden = deney tek eksenli, parça çok eksenli → tek σv. En büyük normal (gevrek), Tresca √(σ² + 4τ²) (sünek, emniyetli), von Mises √(σ² + 3τ²) (sünek, en uyumlu), Coulomb–Mohr (çekme ≠ basma, dökme demir). Seçim: sünek/gevrek, çekme–basma eşitliği, emniyet.
- **V2006G1-1 Şekillendirme faktörleri (2 kez):** beş grup → işlev ve dayanım (mukavemet, rijitlik, güvenilirlik, emniyet, faydalılık, esneklik) · ölçü (boyut, ağırlık, şekil, stil) · imalat (imalat, fiyat, yüzey işçiliği, kontrol) · çalışma (sürtünme, yağlama, aşınma, gürültü, termal) · ömür (korozyon, bakım).
- **V2010G1-3 Wöhler (2 kez):** σg–log N; özdeş parlatılmış numuneler farklı genliklerde kırılana kadar; zaman mukavemeti bölgesi (eğik) + sürekli mukavemet σD (yatay, çelikte ND ≈ 10⁷); hafif metalde yatay yok (10⁸).
- **V2009Y1-3 Smith (2 kez):** eksen σm–σ; 45° doğrusu; ±σD (σm = 0); σT noktası (alt = 0, σm = σT/2); σAk'da yatay kesim; alt eğri simetrik. Kullanım: σm'den düşey çık, üst eğri ile 45° arası izin verilen genlik σD′. σm büyüdükçe genlik küçülür.
- **V2012B1-1 Sürekli ve zaman mukavemeti:** sürekli = sonsuz tekrara dayanılan genlik (Wöhler'in yatayı); zaman = belirli N'ye kadar dayanılan genlik (eğik kısım). Parçada σD,parça = b0·b1·σD/βk.

## Kaynak

Kaynak sözellerinin anahtarı üç kelime: karbon, kalite, kuvvet akışı. 2025 vizesinin 1. sorusu bunlarla kurulmuş bir doğru–yanlıştı.

- **V2025G1-1 Doğru–yanlış (2025):** a) Y: C > %0,22'de ısıdan etkilenen bölge sertleşir, çatlar. b) D: ön ısıtma soğumayı yavaşlatır. c) D: taşıyan alan a·l aynı, dikiş hacmi ≈ a²·l/2 ince dikişte küçük. d) D: alında kuvvet akışı düz, çentik az. e) Y: kaynak ısısı soğuk sertleşmeyi bozar, gevrekleştirir.
- **V2001G1-1 Malzeme özellikleri:** C < %0,22 (St37, St52, GS38, GS45); St50–70 yalnız ön ısıtmayla; Si, S, P zorlaştırır, Cu, Ni, Cr, Mo, V zorlaştırmaz; alaşım > %10 özel elektrot; sünek ve tok; elektrotla aynı ergime sıcaklığı; soğuk sertleşmiş çelik ve dökme demir uygun değil.
- **V2006G1-2 Artı–eksi:** artı = hafif (delik, bindirme, baş yok), yüksek mukavemet, kolay imalat ve değişiklik, büyük ve karmaşık yapı, kalıpsız. Eksi = iç gerilme ve çarpılma, gizli hata, gevrek kırılma, tavlama masrafı, her malzeme olmaz, çentik → dinamik dayanım düşük.
- **V2006Y1-4 Kalite grupları (2 kez):** etkenler = malzeme, hazırlık (ağız, kök), yöntem ve elektrot, kaynakçı, kontrol. I. kalite tam kontrol v2 = 1,0; II. kısmi kontrol 0,8; III. kontrolsüz 0,5.
- **V2005Y1-1 Emniyet gerilmesi:** σkem = v1·v2·v3·σem; σem statikte σAk/S, dinamikte σD/S ya da σT/S. v1 dikiş şekli (statikte 1), v2 kalite, v3 gerilme türü (köşe dikişinde 0,8). Kontrol: σv ≤ σkem.
- **V2005Y1-3 Profil, lama, eğilmiş sac:** aynı kesit alın dikişi, farklı kesit eğimli geçiş; kalınlık farkında kalın parça inceltilir; köşe bükülerek yapılır, dikiş bükülme yerine değil düz kısma; dikişler kesişmez, birikmez; kök basıda kalır.

## Cıvata

Cıvata sözellerinin yarısı ön gerilme üçgeninden çıkar: Fz = Fiş·Cz/(Cz + CD) ve F′ön = Fön − Fiş·CD/(Cz + CD). Cz küçülürse yorulma iyileşir, sızdırmazlık zorlaşır.

- **V2010G1-5 Dinamik cıvatada hasar (3 kez, 2025):** %65 somunun ilk dişi, %20 diş çıkışı, %15 baş geçişi. Neden: cıvata uzar, somun kısalır, ilk diş yükün yaklaşık yarısını taşır. Önlem dört grup: ek kuvveti küçült (uzar cıvata, burç, yüksek ön gerilme), yükü dişlere yay (asma somun, esnek somun, düşük E'li somun), çentiği azalt (yuvarlatma, ovalama, büyük yarıçap), eğilmeyi önle (paralel yüzey, küresel pul).
- **V2005GF-2 Ön gerilmenin faydası (2 kez):** şart F′ön > 0 → sızdırmazlık, ayrılmama ve kaymama (sürtünme taşır), yorulma (cıvataya yalnız Fz), oturma montajda biter, gevşemeye karşı. Üçgeni çiz.
- **V2009BF-1 Sıkışan burç (2 kez):** cıvata uzar → Cz = EA/l küçülür → doğru yatıklaşır → Fz küçük (yorulma) ve aynı oturma daha az ön gerilme kaybettirir (gevşeme, sızdırmazlık).
- **V2011BF-3 Uzar cıvata:** şaft ≈ 0,9·d3, uzun. Fz ve genlik küçük, oturma kaybı küçük, darbe enerjisi depolanır; bedeli F′ön azalır. Aynı etki: burç + uzun cıvata, uzar saplama, esnek pul, tabak yay.
- **V2006G1-4 Cz ve sızdırmazlık:** Cz büyürse parçaya düşen pay azalır, F′ön büyük kalır → sızdırmazlık iyi, ama Fz büyür. Cz küçükse tersi.
- **V2009B2-1 Dişte yük dağılımı:** ilk diş ≈ yarı yük; asma (çekme) somun, yuvalı ya da konik somun, düşük E'li somun malzemesi, ovalanmış diş. Somun boyunu artırmak işe yaramaz.
- **V2013B2-1 Motor kapağı uzar cıvatası:** dört hasar türüne göre kontrol: akma (sıkma burulması + ısıl genleşme farkı), yorulma (genlik), gevşeme (oturma, sürünme, conta), yüzey basıncı (baş altı). Önlem: ön gerilmeyi %70–80'e indir, kalite ya da çap artır, uyumlu malzeme, burç, ovalanmış diş, sert geniş pul.
- **V2006G1-3 Vida profilleri (2 kez):** metrik 60° bağlama; Whitworth 55° boru; trapez 30° hareket; testere 3°/30° tek yönlü büyük yük; kare en yüksek verim, zor imalat; yuvarlak kirli ve darbeli ortam. Neden: μ′ = μ/cos(β/2).
- **V2001G1-4 Üçgen–trapez–kare:** kullanım (bağlama / hareket / hareket), sürtünme (büyük / orta / küçük), verim (düşük / orta / yüksek), otoblokaj (kesin / genelde / kolay kaybolur), dayanım ve imalat (iyi / iyi / zayıf, zor).
- **V2006Y2-1 Çok ağızlı vida:** h = n·P, tan α = nP/(π·d2); hızlı ilerleme, yüksek verim, otoblokaj kaybolabilir → hareket vidası.
- **V2010G1-2 Verim ve %50 sınırı (2 kez):** η = tan α/tan(α + ρ′); otoblokaj α ≤ ρ′; sınırda η = (1 − tan²ρ′)/2 < 0,5.

## Lehim ve yapıştırma

İkisinde de birleştirme tabakası kaymada güçlü, çekme ve soyulmada zayıf; şekillendirme ve optimum boy bu tek gerçekten çıkar.

- **V2005Y1-2 Lehim özellikleri ve sınıfları:** ana metal erimez, lehim kılcal etkiyle 0,05–0,2 mm aralığa dolar, difüze olur. Artı: farklı metaller, az ısı, çarpılma yok, sızdırmaz, iletken. Eksi: düşük mukavemet, sıcağa uygun değil. Yumuşak < 450 °C (elektronik, radyatör), sert 450–1150 °C (boru, bisiklet kadrosu, takım ucu).
- **V2006Y1-2 Optimum lehim boyu:** τL·b·l = σem·b·s → l_opt = (σem/τL)·s; pratikte l = (3…5)·s; daha uzunu israf, uçlarda gerilme yığılır.
- **V2009Y1-1 Teleskopik lehim, burulma:** τL·π·d²·l/2 = τem·Wp → l_opt = 2·τem·Wp/(π·d²·τL).
- **V2012B1-2 F–l/s eğrisi:** önce doğrusal (lehim kayar), uç yığılmasıyla yataylaşır, sacın σem·b·s sınırında kesilir (sac kopar); kesişim l_opt/s = σem/τL. Uçları inceltmek yığılmayı azaltır.
- **V2006Y1-1 Yapıştırıcı tipleri:** termoset (kalıcı sertleşir, yük taşır) ve termoplastik (ısıda yumuşar, hafif yük); tek ve iki bileşenli; epoksi (metal, uçak), poliester (kompozit), siyanoakrilat (hızlı), anaerobik (vida emniyeti, mil–göbek, flanş), hot melt (ambalaj).
- **V2010B1-2 Yapıştırmanın avantajları (2 kez):** düzgün yüzey (uçak paneli), kesit zayıflamaz ve gerilme yayılır (sandviç panel), titreşim söndürür (fren balatası), farklı malzeme (ön cam), sızdırmaz (flanş), yalıtkan ya da iletken, artık gerilme yok, ucuz.
- **V2012B1-4 Özellikler ve sınıflandırma (2 kez):** türler (yukarıdaki) + artılar + eksiler (80–120 °C'de dayanım düşer, yüzey hazırlığı, soyulmaya zayıf, yaşlanma, muayene zor) + kullanım (gövde, balata, cam, elektronik, vida emniyeti).
- **V2005Y1-4 Konstrüktif tedbirler:** alın yerine bindirme, pahlı alın, çift ek lama; soyulmaya karşı kıvrık kenar, perçin, kenet; uçları incelt; boruda teleskopik geçme; bindirme optimumda.
- **V2010G1-4 Lehim ve yapıştırma şekillendirme (3 örnek çiz):** düz alın → pahlı alın ya da çift ek lama; tek bindirme → çift ya da kıvrık bindirme; boru alın → teleskopik geçme.

## Mil–göbek

Sözel soruların en çok geldiği konu (20 soruluş); her cevabın başında "moment sürtünmeyle mi, şekille mi iletiliyor?" sorusu var.

- **V2009GF-3 / V2012Y1-4 Konik geçme (4 kez):** N ≈ p·π·dm·b. Takma Fe = N·(sin α/2 + μ·cos α/2); moment M = μ·N·dm/2 = μ·Fe·dm / \[2·(sin α/2 + μ·cos α/2)\]; sökme Fs = N·(μ·cos α/2 − sin α/2). Otoblokaj: Fs > 0 → tan(α/2) < μ, yani α/2 < ρ. Koni şeklini kuvvetlerle çiz.
- **V2005GF-4 Sürtünme korozyonu (3 kez):** göbek kenarında, mil eğilip burulurken rijitlik farkından mikron kayma → oksit tozu, çukur → çentik etkisi, sürekli mukavemet ve sıkılık düşer. Tedbir: göbek kenarı esnek (incelt, oyuk), mil göbek altında kalın, yeterli sıkılık, sertleştirme ya da haddeleme, MoS₂ ve yağlayıcı.
- **V2001G1-2 Enine pres geçme (2 kez):** göbek ısıtılır ya da mil soğutulur, kuvvetsiz geçer; pürüzler ezilmez, aynı sıkılıkla daha büyük moment. Hesap: M → p_min → Lamé → + ΔU → tolerans → U_maks ile gerilme. Örnek: dişli, rulman bileği, tekerlek bandaı.
- **V2009GF-1 Oyuk kama (2 kez):** kanal yalnız göbekte, kama altı içbükey, üstü 1:100, çakılır; moment yalnız sürtünmeyle; mil zayıflamaz, küçük ve darbesiz moment. Kontrol: k·M ≤ μ·FN·d, p = FN/(b·l), eğim otoblokajlı.
- **V2009GF-2 Profilli miller (2 kez):** şekil bağlı; düz yanlı kamalı (4–20 kama, içten ya da yandan merkezleme), evolvent dişli (dayanımlı, kendi merkezler), kertik dişli (küçük çap), poligon (çentiksiz). Dört kesit çiz.
- **V2012Y1-1 Pres geçme toleransları:** U_min = ei − ES moment şartından (+ ΔU); U_maks = es − EI göbeğin akmamasından; delik H7, mil toleransı bu aralığa göre (ör. s6). Tolerans alanlarını çiz.
- **VX-4 En büyük ve en küçük boyut fazlalığı:** küçüğü moment hesabına, büyüğü gerilme kontrolü, presleme kuvveti ve montaj sıcaklığına girer.
- **V2006Y1-3 Çakma kuvveti–zaman:** F = μ·p·π·d·x ile doğrusal artış, duruşta sıçrama (statik > kinetik sürtünme), sonda μ·p·π·d·b; sökme kuvveti daha büyük; tam taşıma iki günlük oturmadan sonra (hemen sonra ≈ %70).
- **V2005Y2-1 Basınçlı yağ:** kanal + çevresel oluk, 1000–2500 bar; göbek genişler, yağ filmi μ'yü düşürür; büyük sıkılıklı geçmeler bozulmadan takılıp sökülür; konikte göbek kendiliğinden kayar, somunla tutulur.
- **V2005Y2-2 Kamada basınç dağılımı:** göbek boyunca momentin girdiği uçta en büyük; çevrede bölüntü hatasıyla birkaç diş taşır; pah yüksekliği azaltır → taşıma oranı ≈ 0,75, göbek boyu ≈ (1…1,5)·d.
- **V2011BF-2 Feder:** üstte boşluk, yalnız yan yüzeyler, ön gerilme yok; amaç ezilmeme; kesit standarttan, boy hesaptan: Ft = 2·M/d; p = Ft/(t1·l), Ft/(t2·l), τ = Ft/(b·l); büyük boy (+ b yuvarlak uçta).
- **V2001G1-3 Sıkma geçme denge denklemi:** D'ye göre Fön·lS = FN·lN; k·M = μ·FN·d; p = FN/(d·b).

## Perçin, pim, perno

Perçinde dört hasar şekli, pimde üç kontrol, pernoda çatal–göz modeli: hepsi kesme, ezilme ve eğilmenin farklı yerlerde okunması.

- **V2010B1-4 Perçin hesap kriterleri (3 kez, 2025):** şaft kesilir τ = F/(z·m·πd²/4); delik ezilir p = F/(z·d·s_min); levha net kesitte kopar σ = F/\[(b − z_krit·d)·s\]; kenar yırtılır τ = F/\[z·2(e1 − d/2)·s\]. Kuvvet önce sürtünmeyle; eksantrikte F·l·ri/Σr² eklenir. Dört küçük şekil çiz.
- **V2012B1-5 Levha zayıfsa:** hasar levhada başlar → ezilme belirleyici (z = F/(d·s·p_em,levha)), net kesit, kenar mesafesi büyük; perçin kesmesi zaten yeter; küçük çap, çok perçin.
- **V2009GF-4 Eğilmeye çalışan pim (2 kez):** pimde eğilme σ = F·h/(πd³/32), kesme τ = 4F/(πd²), gömülü kısımda p_maks = F·(4 + 6h/t)/(d·t); t/d = 4…5.
- **V2012B2-3 Perno:** göz F, çatal kolları F/2; eğilme M = F(b + b1)/4 (çap buradan), iki kesitte kesme, gözde F/(b·d), çatalda F/(2·b1·d) ezilme; kopilya ya da Seeger ile eksenel emniyet.

## Şekillendirme soruları

Puan çizimden gelir; dört kural: kuvvet akışı düzgün, çentik ve ani kesit yok, tabaka en iyi taşıdığı zorlanmada, dikiş yüksek gerilmeden uzak.

- **V2025G1-3 Boru–levha (2025):** F levhada eğilme yapar. Boru alın alına değil, levhadaki deliğe geçirilir; iki yüzden çevresel köşe dikişi (ya da burçla sert lehim, teleskopik); moment büyükse üçgen takviye. Kötü ve iyi yan yana çiz.
- **V2014G1-4 Kalın sac, üç yöntem:** kaynak = X ağzı, iki taraftan simetrik dikiş; sert lehim = pahlı alın ya da çift ek lama (lehim çekme taşıyamaz); perçin = çift ek lamalı alın, çift tesirli perçinler.
- **V2012Y1-3 Lehim ile kaynak:** benzer = çözülemez, çentik ve yığılmadan kaçın, kuvvet akışı düzgün. Farklı = kaynakta ana metal erir, alın dikişi çekme taşır, kaynak ağzı açılır, ısıl çarpılma; lehimde metal erimez, yalnız kayma, bindirme ya da teleskopik, kılcal aralık, düşük ısı.

## Kitapçık ile slaytın ayrıldığı yerler

Sınavda slayttaki hâli yaz.

| Konu | Kitapçık | Slayt |
| --- | --- | --- |
| Kaynak emniyet gerilmesi | v1·v2·v3·v4 | σkem = v1·v2·v3·σem |
| III. kalite | hesapta kullanılmaz | v2 = 0,5 |
| Köşe dikişinde v3 | 1 alınmış | 0,8 |
| İlk dişin yük payı | üçte bir | yaklaşık yarısı |
| Perno momenti | F(b + 2s)/8 | F(b + b1)/4 |
| Hasar hipotezi şartı | σ1 ≥ Rm/S | σ1 ≤ Rm/S |
| Kaynak malzemesinde alaşım | Cr, Mo, Ni zorlaştırır | Si, S, P zorlaştırır; Cu, Ni, Cr, Mo, V zorlaştırmaz |
