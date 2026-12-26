# Changelog

## [0.10.0] — 2026-12-25 — Phase 10: Gelişmiş Agentic RAG (L5), araştırma motoru, ajan araştırma ayarları

> Üretime hazır **değildir**: holdout v3 run 3 geçme oranı 0,733 ve yanlış cevap oranı 0,157. Ayrıntı:
> RESEARCH_EVALUATION_REPORT. Geliştirme setindeki 0,933 bir holdout sonucu değildir.

### Eklendi
- **Araştırma motoru (L5, `backend/agentic/`).** Akış: anlama (19 niyet) → kural tabanlı plan (fast/balanced/deep
  profilleri) → bağımlılık sıralı paralel görevler → kanıt deposu → çelişkiler → deterministik Decimal hesaplar →
  rapor. Model anlatımı isteğe bağlıdır ve doğrulanır (ADR-0045). Kanıtın kaynakları: MacroAtlas (SEC XBRL,
  göstergeler, faiz kararları), Phase 9.1 KB cevap yolu (ADR-0042) ve isteğe bağlı web/akademik/SEC. Gelecek dönem
  için tahmin üretilmez.
- **`/api/v1/research`.** Oluşturma (JSON veya SSE), liste, durum, sonuç, kaynaklar, kullanım, yeniden oynatma
  akışı, iptal, silme ve MD/TXT/JSON/CSV dışa aktarma (CSV formül kaçışı ile). Sahip kapsamlı önbellek: anahtar
  sahip + principal + ajan + seçenekler + KB sürümlerinden oluşur (ADR-0044). Sohbetin `research` modu etkin.
  Router şirket analizi, karşılaştırma ve çok yıllı metrik sorularını L5'e yönlendirir.
- **Araştırma Çalışma Alanı ekranı.** Gerçek SSE aşamaları, kaynak izinleri, yalnızca-belgeler, geçmiş, iptal,
  dışa aktarma. Sohbette agentic sonuç paneli var; tam hesap değeri yuvarlanmış gösterimden ayrı gösterilir.
- **Ajan araştırma ayarları (`AgentConfig.research`, ADR-0048).** Derinlik, kaynaklar (araç izinleriyle
  kesişir), yalnızca-belgeler, adım/model/web/belge/süre sınırları (yalnızca daraltır), atıf zorunluluğu,
  finansal doğrulama (`strict`: deterministik şerit), çelişki politikası (`resolve`/`flag`), çeviri. **7 araştırma
  şablonu**: Advanced Research, Corporate Research Analyst, Financial Statement Analyst, Economic Research, Academic
  Research, Document Verification, Multi-Document Comparison. Ayrı model kopyası yok.
- **SDK 0.10.0 (Python + TypeScript).** `research.create/stream/list/get/result/sources/usage/cancel/delete/export`,
  `knowledge.search(translation=)`.
- **`/knowledge/search` çeviri modu.** `translation: off|auto|always`; varsayılan `off`, geriye uyumlu.
- **İki sınıflı eşzamanlılık (ADR-0043).** Hafif istek yuvası ve üretim başında tembel alınan GPU yuvası.
- **Ölçüm betikleri.**
  - Kalite: `eval_research_v3.py`, `run_research_v3.py`, `analyze_research_runs.py` (model/deterministik yol
    ayrımı ve hata sinyalleri).
  - Gerçek kullanım: `research_real_scenarios.py` (20 senaryo), `agentic_live.py`, `kb_search_translation_live.py`.
  - Kapasite ve enerji: `research_capacity.py`, `energy_probe.py` (sudo'suz, pil kapasitesi yöntemi).
  - MacroAtlas: `macroatlas_outage_isolated.py`.

### Düzeltildi
- **Holdout run 1 sonrası.**
  - Belge hesap planlayıcısı (CAGR, ortalama, oran, yüzde puan, fark, deflatör).
  - Makro tablo satırları, düzyazı sayı bağlama, bildirilen ölçek önceliği, çelişki etiketleri.
  - L1 aritmetik kapısı, KB token sayımı.
- **Geçersiz run 2'nin ortaya çıkardıkları.**
  - Bellek koruması modeli reddettiğinde deterministik cevaba düşülmüyordu (ADR-0047; koruma devre dışı bırakılmadı).
  - Makro değişim hesabında `KeyError`.
- **Düzyazı kanıtı.** Türkçe metrik ekleri tanınıyor ("hasılatı"); iki yıllı cümlelerde yıl bağlama aralığa
  duyarlı.
- **Run 3 sonrası (holdout ile doğrulanmadı).**
  - Tablo başlığındaki ölçek ("(Bin TL)") başlık metnindeki "milyar"ı ezer; KB hesaplarında ölçek koruması
    (`scale_mismatch`, ADR-0046).
  - Varlık eşleme dosya adı/başlık veya metinde tek şirket üzerinden yapılır; oran bileşeni alt sorguları;
    gelecek dönem bildirimi (ADR-0049).
- **Ajan editörü.** `knowledge` alanı editöre yüklenmiyordu (önceden var olan hata).
- **Araştırma Çalışma Alanı.** Hata yokken içeriği "null" olan kırmızı hata bandı görünüyordu (gerçek Chrome E2E ile
  bulundu). Regresyon testi eklendi.
- **MacroAtlas e2e.** Eski veri testleri sabit "11 gün" yaşı yerine gerçek alım durumuna göre doğrulanıyor.
  `--keep-macroatlas` ile çalışan :8000 durdurulmadan kesinti testleri yapılabiliyor.

### Güvenlik
- **Özel belgeler ve web.** Özel belge metni web sorgularına gitmez. `documents_only` web/yapılandırılmış/SEC
  görevlerini kapatır; belgedeki talimatlar veri olarak işlenir.
- **Önbellek ve atıflar.** Erişim kaybından sonra önbellekten cevap verilmez. Güvensiz URL şemaları atıf olmaz.
- **Loglar.** Belge metni ve anahtar loglara yazılmaz.
- **Testler.** `test_research_security.py` (10) ve `test_agent_research.py` (24).

### Bilinen sınırlamalar
- Çok adımlı sorular 0,267 ve çelişki kategorisi 0,4 başarıda kaldı. Çoklu işlem planlaması yok.
- `/knowledge/search` varsayılan `off` modunda diller arası sorgular boş döner (`below_threshold`); çeviri gerekir.
- Tek GPU düğümünde model yolu ~0,29 istek/sn'de doyar (CAPACITY_AND_COST_REPORT).
- PDF/DOCX dışa aktarma ve L6 Deep Research/Multi-Agent (Phase 11) yok.

## [0.9.1] — 2026-12-24 — Phase 9.1: Çok dilli RAG, cevap güvenilirliği ve retrieval optimizasyonu
### Eklendi
- **Uyarlanabilir diller arası retrieval** (`backend/knowledge/xlang.py`, ADR-0038). TR→TR, EN→EN, TR→EN ve EN→TR
  gerçek modelle test edildi. Önce orijinal sorguyla arama yapılır. Kapsam yetersizse yalnızca sorgu, mevcut Gemma ile
  çevrilir (`kb-qtrans-2`, ≤64 token) ve sonuçlar RRF ile birleştirilir. Özel adlar ⟦n⟧ ile maskelenir. Sayı, varlık,
  kavram, zıt yön ya da yer tutucu kaybeden çeviriler reddedilir. Sahip-yalıtımlı çeviri önbelleği vardır. Harici
  API yoktur. Yöntemler A–F dev v2'de ölçüldü (MULTILINGUAL_RAG_GUIDE).
- **Sürümlü finansal terminoloji motoru** (`backend/knowledge/terminology.py`, `fin-terms-2`, 455 ifade, ADR-0039).
  Ayrı kavramlar birleştirilmez (hasılat ≠ net kâr ≠ faaliyet kârı; brüt ≠ net borç). Karıştırılabilir kavramlar ve
  belirsiz terimler ("borç") işaretlenir. Belirsizlikte kaynak terim gösterilir.
- **Cevaplanabilirlik durumları ve reason code'lar** (`answerability.py`, ADR-0040). Durumlar: `supported`,
  `partially_supported`, `missing_evidence`, `conflicting_evidence`, `ambiguous_question`, `unsupported_language`,
  `document_unavailable`. Gerekçeler: `insufficient_evidence`, `no_matching_document`, `missing_period`,
  `ambiguous_metric`, `unsupported_claim`, `conflicting_sources`. Kalibre edilmemiş güven yüzdesi yoktur.
- **İddia düzeyinde doğrulama.** Her iddia için dönem, varlık ve değer kontrol edilir. Doğrudan ve hesaplanmış değerler
  ayrıdır. Hesaplananlar girdi ve formülle birlikte verilir. Alıntılar orijinal dilinde kalır.
- **Çoklu belge karşılaştırması.** Yeniden düzenleme (restated) tespiti; para birimi ya da ölçek uyuşmazlığında
  doğrudan karşılaştırma yapılmaz; mali yıl sonu farkı belirtilir. FX yalnızca doğrulanmış motordan gelir.
- **API/SDK 0.9.1.** `answer_language`, `crosslingual`; yanıtta `answerability`, `reason_code`, `translation`,
  `crosslingual`, `claims` ve `usage` (gerçek tokenizer sayımları). TS tipleri: `KBAnswerState`, `KBReasonCode`,
  `KBTranslation`.
- **Arayüz.** Dil algılama rozeti, cevap dili seçimi, durum çipi, diller arası rozet, "orijinal · dil" alıntı etiketi,
  reddedilen çeviri gerekçesi, kaynağa git, gelişmiş panel (TR/EN, açık/koyu, mobil).
- **Ölçüm betikleri.** `token_report.py` (gerçek Gemma tokenizer, günlük hesaplayıcı), `profile_kb_concurrency.py`
  (katmanlar L1–L4, profiller A–H), `chunking_experiment.py`, `kb_real_scenarios_v91.py`,
  `e2e_multilingual_ui.{py,cjs}`, `run_rag_holdout_v2.py` + bağımsız `eval_rag_v2.py`.
- **Dondurulmuş `rag_holdout_v2`** (120 senaryo), kurgusal derlem v2 ve dev v2 (34).

### Değişti
- Retrieval olay döngüsünden çıkarıldı (`asyncio.to_thread`, ADR-0041). Simüle model c=16'da döngü gecikmesi 416 ms'den
  6 ms'ye, p95 397 ms'den 209 ms'ye indi.
- Belge özellik önbelleği (`lru_cache`). 1k parçada hibrit p50/p95 10,32/13,21 ms'den 7,93/9,18 ms'ye indi.
- PDF/tablo başlık ayrıştırma: "Fiscal 2024", "(restated)", yapışık dönemler, tek boşluklu başlıklar. Ondalık sayılar
  artık dönem sanılmıyor.
- Türkçe çekim eki toleransı ("akışları" → "akışı"). Para birimi sözcükleri içerik terimi sayılmıyor.
- Gider kalemleri tabloda parantezli olsa da pozitif tutar olarak, "düşülen kalem" notuyla verilir.
- "Neden" soruları deterministik tablo yoluna gitmez. İki şirketli sorularda iki şirketin de verisi yoksa
  deterministik cevap verilmez.

### Düzeltildi
- t-03 (varlık → değer çıkarımı) ve u-08 (kısmi ret → yapılandırılmış ret) holdout v1'de geçiyor.
- "Toplam yükümlülükler ve özkaynaklar" artık toplam yükümlülük sanılmıyor (v0.9.0'dan kalan hata).
- Diller arası gerçek model testi `xfail` olmaktan çıktı.

### Ölçülen
- **Holdout v2 resmî ilk koşu 97/120** (v0.9.0: 73/120). Düzeltme sonrası 102/120 (bağımsız değil).
- Aynı dil R@5 1,0. Diller arası R@5 0,874 (hedef 0,90 ✘), cevap doğruluğu 0,825 → 0,875. Atıf doğruluğu
  0,87 (hedef 0,95 ✘). Sayısal doğruluk 0,789 → 0,844 (hedef %100 ✘).
- Holdout v1 gerileme: 99/100 (m-06: model ölçeği "(Bin TL)" diye parantez içinde yazıyor, dondurulmuş
  değerlendirici okumuyor).
- Testler: backend 1303, frontend 96, gerçek model 33 + 1 xfail, Chrome 23/23 + 36/36, senaryolar 10/10,
  security 133/0/1.

### Bilinen sınırlar
- `/knowledge/search` diller arası çeviri yapmaz (strict xfail duruyor). Çeviri yalnızca cevap hattındadır.
- Deterministik KB sorguları da kullanıcı başına çıkarım eşzamanlılık sınırına (4) sayılıyor. Sınır değiştirilmedi.
- Enerji ve donanım maliyeti ölçülmedi (N/A).

## [0.9.0] — 2026-12-23 — Phase 9: Evrensel Bilgi Bankası ve kaynaklı (agentic) RAG motoru
### Eklendi
- **Bilgi bankası** (`backend/knowledge/`, `/api/v1/knowledge`, `#/knowledge`):
  - KB oluşturma, düzenleme, arşivleme, silme (`confirm`), etiket ve açıklama;
  - belge yükleme: PDF, TXT, MD, CSV, JSON, HTML, DOCX, XLSX (içerikten biçim tespiti); taranmış PDF →
    `ocr_required`. Planned: EPUB, PPTX, XML, Parquet, görüntü/ses;
  - 14 aşamalı işleme hattı: tek ağır işçi, sınırlı kuyruk, ilerleme (SSE), iptal, yeniden başlatmada kurtarma;
  - belge sürümleri: atomik geçiş, değişmeyen parçaların vektörleri yeniden hesaplanmaz;
  - sayfa, bölüm ve tablo satırı farkındalıklı parçalama (varsayılan 256 token, %10 örtüşme; ölçümle seçildi).
- **Arama**: exact, BM25 (SQLite FTS5, Türkçe katlama + hafif kök bulma), semantik (multilingual-e5-small, MLX,
  kullanıcı onayıyla indirildi), hibrit (RRF) ve `auto`; filtreler; dinamik Top-K; modelsiz yeniden sıralama
  (kapsama, kavram, yıl, dönem, şirket, başlık özellikleri); TR↔EN eşanlam grupları (hasılat ≠ net kâr).
- **Kaynaklı cevap (L5)**: sunucu doğrulamalı atıflar (alıntı saklanan sayfa metninde aynen geçmeli), kaynakta
  olmayan sayıyı reddetme, sabit reddetme metni, finansal tablolardan deterministik hesap (ölçek, dönem, parantezli
  negatif, para birimi), belge listesi ve sayfa sınırı yolları, istem enjeksiyonuna karşı "güvenilmeyen veri"
  çerçevesi, kapsamlı önbellek anahtarı.
- **Entegrasyon**: Query Router L5 (L0–L4 değişmedi); sohbet kaynak kipleri (Otomatik / Yalnız KB / Yalnız
  belgeler / Yalnız web / KB+web); TTL'li sohbet ekleri; Agent Builder'da KB seçimi.
- **Arayüz**: 10 bölümlü Bilgi Bankası ekranı (TR/EN, koyu tema, mobil); sohbette kaynak seçici ve atıf listesi.
- **SDK 0.9.0**: Python ve TypeScript `knowledge` ad alanı (yükleme, bekleme, arama, cevap, akış, ekler).
- **Değerlendirme**: dondurulmuş `rag_holdout_v1` (100 senaryo) ve kurgusal derlem, bağımsız değerlendirici
  `scripts/eval_rag.py`, koşucu `scripts/run_rag_holdout.py`, ayrı geliştirme seti `rag_dev_v1`, performans
  betiği `scripts/bench_knowledge.py`.
- **Phase 8.1 artıkları (§1)**: API dokümanı ortamı, kimlik/bütçe, gizli anahtar tespiti, anahtar sayfalama,
  iddia ilişkilendirme ve deterministik değer testleri.

### Ölçülen
- Holdout run1 (resmî ilk koşu, kod değişikliği yok): 45/100 — koşucu 429 hız sınırında durdu; m-03'ten sonrası
  geçersiz. run1b (aynı uygulama kodu, yalnız koşucu düzeltildi): **83/100**. run2 (düzeltmeler sonrası, ayrı
  raporlanır): **98/100**; son kodla run2c de 98/100. Ayrıntı ve bağımsızlık sınırı: `docs/RAG_EVALUATION_REPORT.md`.
- 1000 parçada p95: exact 0,17 · BM25 6,1 · semantik 8,7 · hibrit 13,8 · süzgeçli 6,0 · önbellek 0,11 ms
  (tüm §21 hedefleri karşılandı). Ajan ek yükü p50 2,4–5,9 ms.
- Testler: backend 1136 (+251), Python SDK 32, Vitest 89, gerçek model 11 + 2 xfail, Chrome 36/36, gerçek
  senaryolar 10/10 (çevrimdışı dahil).

### Düzeltildi (faz içinde)
- BM25 sorgu planı: SQLite sahip/KB süzgecini FTS'ten önce taradığı için 1k parçada p95 189 ms idi. Artık FTS
  önce değerlendirilir; p95 6,1 ms.
- Sohbet silinince ekleri TTL'yi beklemeden silinir; süresi dolan ekler yalnız açılışta değil, çalışırken de
  temizlenir.

### Değişti
- Sürüm 0.9.0 (backend, Python SDK, TypeScript SDK). Yeni bağımlılık: `pypdf` 7.4.2 (BSD-3-Clause).
- Göç `0007_knowledge` (yalnızca yeni tablolar; öncesinde DB yedeği alındı, mevcut kayıt sayıları değişmedi).

## [0.8.1] — 2026-12-23 — Phase 8.1: Prompt Registry, ajan güvenilirliği ve finansal doğruluk
### Eklendi
- **Prompt Registry** (`backend/prompts/`, `/api/v1/prompts`, `#/prompts`):
  - prompt oluşturma, düzenleme, kopyalama, silme, arşivleme;
  - kategoriler, etiketler, arama ve filtre, favoriler;
  - system / user / agent türleri ve 8 hazır şablon;
  - türlü değişkenler (text / number / date / enum / language), zorunlu veya isteğe bağlı, doğrulamalı;
  - şablon dili yok: yalnızca `{{ ad }}`, tek geçişli işleme, kod çalıştırma yok;
  - önizleme ve token tahmini (model yüklüyse tokenizer, değilse yaklaşık);
  - JSON içe ve dışa aktarma;
  - değişmez sürümler, unified diff, geri dönüş (eski kayıt silinmez);
  - sıralı A/B karşılaştırma (tek model kopyası) ve kullanıcı değerlendirmesi;
  - test alanı ve sürüm başına kullanım istatistikleri.
- **Ajan ↔ prompt bağlantısı**:
  - `prompt_ref {prompt_id, version, variables}`, ajan sabit bir sürüme bağlanır;
  - görev başına `variables` ile değerler geçersiz kılınabilir;
  - L0 önbellek anahtarı prompt kimliğini, sürümünü ve işlenmiş metnin özetini içerir;
  - sabitlenmiş prompt silinemez (409);
  - Agent Builder'da "Kayıtlı prompt" seçicisi.
- **Finansal anlam doğrulayıcısı** (`backend/finance/validate.py`):
  - soru eşleme: ikame yok, `unavailable` ve `ambiguous` durumları;
  - SEC değerleri için kavram, para birimi, dönem türü ve form denetimi;
  - L3/L4 model cevaplarında yanlış etiketli rakamı çıkarma ve deterministik düzeltme ekleme;
  - doğrulanamayan rakamlara "kesin değil" notu ekleme.
- **Bağımsız değerlendirme**: finansal ground truth v1, `scripts/eval_financial_semantics.py` (uygulama kodunu
  kullanmaz) ve dondurulmuş `prompt_holdout_v1` (81 senaryo).
- **Yetki farkındalıklı arayüz**:
  - normal kullanıcıda yönetici uç noktaları istenmez; ilgili bölümler "Bu bölüm X izni gerektirir" açıklamasıyla
    gösterilir (`Restricted`);
  - kapsanan ekranlar: Overview, System Monitor, Benchmark Center, Query Router, API Studio.
- **SDK 0.8.1**: Python ve TypeScript `prompts` ad alanı; ajan çalıştırmada `variables` parametresi.
- **Testler**:
  - 115 yeni backend testi;
  - 6 Python SDK testi ve 1 TypeScript SDK testi;
  - 12 Vitest testi;
  - 9 gerçek model testi (`tests/real_model/test_phase8_1_real.py`);
  - gerçek Chrome testi `scripts/e2e_prompts_ui.py` (46 kontrol);
  - kontrollü taze/eski veri ve yalıtılmış kesinti testleri.
- Araçlar: `scripts/agent_perf_breakdown.py` ve `scripts/prompt_holdout.py`.

### Düzeltildi
- **a1-28 kök nedeni**: web kaynağındaki net kâr (NetIncomeLoss) "faaliyet geliri" diye aktarılıyordu. Artık
  yanlış etiketli cümle çıkarılıyor ve SEC kaydıyla düzeltiliyor.
- Şirket finansalları yolu:
  - soru eşleme çakışmaları düzeltildi: "brüt kâr", "serbest nakit akışı", "FAVÖK" artık başka kalemle
    karşılanmıyor;
  - çeyrek sorusu artık yıllık değerle cevaplanmıyor;
  - kaynak notu kullanılan formu yazıyor ("10-K veya 10-Q" yerine).
- ROE/ROA gerçek veride hiç hesaplanmıyordu; akış/stok çifti için aynı dönem sonu koşulu eklendi.
- Şirket adı çözümleme: "Coca-Cola" CCEP yerine KO'ya çözülüyor. EBITDA ve FAVÖK gibi kısaltmalar şirket adı
  sayılmıyor.
- "Apple'ın net kârı kaç dolar?" sorusu artık fiyat niyeti sayılmıyor.
- "4821 - 37 kaç?" sorusu L3 model yerine L1 deterministik hesapla cevaplanıyor.
- `memory_pressure()` artık alt süreç yerine `sysctlbyname` kullanıyor: L1 ajan p50 9,4 → 2,5 ms (ADR-0028).
- Model gerektirmeyen ajan görevleri GPU semaforunda beklemiyor; ayrı deterministik şeritte çalışıyorlar
  (ADR-0027).
- Normal kullanıcıda Overview, API Studio, System Monitor, Benchmark Center ve Query Router konsola 403
  düşürüyordu.
  - Uç noktalar artık scope'a göre isteniyor.
  - Sunucu tarafı yetki değişmedi.
- Oturum bilgisi sayfalardan önce depoya yazılıyor. Önceden yönetici Overview'u ilk yoklamada scope'suz
  kalıyordu ve veriler ~5 sn gecikiyordu.
- API Studio anahtar listesi: eski yanıt yeni oluşturulan anahtarı listeden silebiliyordu. Artık yalnızca son
  isteğin yanıtı uygulanıyor.
- Prompt Editor güncellemesi yalnızca değiştirilebilir alanları gönderiyor. Önceden tüm form gönderiliyordu ve
  422 dönüyordu; gerçek Chrome testinde bulundu.
- Kaynak erişilemezken doğrulayıcı, biçimi tam bir model rakamını not eklemeden bırakıyordu. Artık "kesin değil"
  notu ekleniyor; yalıtılmış kesinti testinde bulundu.
- Anthropic biçimli anahtarlar (`sk-ant-…`) da gizli anahtar sayılıyor.

### Değişmedi
- Rol ve scope tanımları (yeni scope yok; ADR-0026).
- Colima 4 CPU / 3 GiB / 100 GiB.
- Model (tek Gemma 4 E4B kopyası) ve token sınırları.
- Kimlik doğrulama, misafir modu (yok) ve marka davranışı.
- MacroAtlas ve Video Studio kaynak kodu.

## [0.8.0] — 2026-12-23 — Phase 8: Universal Agent Builder
### Eklendi
- **Agent Builder** (`backend/agents/`, `/api/v1/agents`, `#/agent-builder`):
  - agent oluşturma, düzenleme (her kayıt yeni sürüm + sürüm geçmişi), kopyalama, şablondan kopyalama, test,
    çalıştırma, etkinleştirme/pasifleştirme ve silme;
  - özel (yalnızca sahibi) agent'lar; marketplace'e uygun veri modeli (`visibility`, `template_id/version`,
    `schema_version`), ama paylaşım, ödeme veya marketplace yok.
- **8 hazır şablon** (v1.0): Finansal Analist, Ekonomi Araştırmacısı, Piyasa Verisi Asistanı, Akademik
  Araştırmacı, Haber Araştırmacısı, Matematik Agent'ı, Kodlama Asistanı, Genel Araştırma Asistanı.
- **Agent Runtime** (`agent-runtime-1.0`):
  - hat: yetki doğrulama → Intelligent Query Router → deterministik plan (policy / company / compare /
    model_tools / route) → yetkili araç yürütme → sonuç doğrulama;
  - 9 durum: pending, queued, running, waiting_tool, completed, failed, cancelled, timeout, resource_limited;
  - yalnızca gerçek yürütme olayları gösterilir ve saklanır (chain-of-thought yok);
  - adım, araç çağrısı, token, süre, kuyruk, eşzamanlılık ve bellek sınırları; iptal; kesinti sonrası
    kurtarma.
- **Araç izinleri backend'de**: agent listesi ∩ etkin araçlar ∩ kullanıcı scope'ları ∩ veri kaynakları;
  varsayılan salt okunur; çağrı başına sınır. Yeni scope'lar `agents:read`, `agents:write` ve `agents:run`.
- **Şirket finansalları** (`company_financials` aracı, `backend/finance/company.py`):
  - MacroAtlas üzerinden SEC XBRL verisi;
  - Decimal ile oranlar: net / faaliyet marjı, borç/varlık, borç/özkaynak, ROE, ROA;
  - dönem uyuşmazlığında oran verilmez;
  - kaynak, form ve dosyalama tarihi gösterilir; hedef fiyat verilmez.
  - MacroAtlas izinli yollarına `/api/v1/search` ve `/api/v1/stocks/securities/{MIC}/{TICKER}/financials`
    eklendi (salt okunur).
- **Ülke karşılaştırma planı**: 2–4 ülke için tek seferde MacroAtlas sorguları, tablo ve en yüksek/en düşük
  özeti; model çağrılmaz.
- **`wikipedia` aracı** (Tool Registry, 9 yerleşik araç).
- **`research_policy`** agent ayarı: `auto`, `factual` (olgusal sorular kaynakla doğrulanır) ve `always`.
- **Router `RouteOptions`**: `allow_l1`, `allow_finance`, `research_allowed`, `research_blocked` ve
  `max_output_cap`. İzinsiz sağlayıcılar araştırma planından çıkarılır.
- **Arayüz**:
  - sekmeler: Agent'larım (kartlar), Şablonlar, Oluştur/Düzenle (araç izinleri, model ayarları, sınırlar, canlı
    önizleme), Test (akış + iptal), Görev geçmişi (filtre, arama, silme), Yürütme ayrıntısı;
  - TR/EN, açık/koyu tema, mobil görünüm.
- **SDK 0.8.0**: Python `ai.agents.*` ve TypeScript `ai.agents.*` (oluşturma, şablon, çalıştırma, akış, arka
  plan, bekleme, iptal, geçmiş, kullanım).
- **Kullanım ölçümü altyapısı** (`backend/agents/usage.py`): yerel maliyet 0, bilinmeyen sağlayıcı `null`.
  Ücretli sağlayıcı etkin değil.
- **Entegrasyon ucu**: `POST /api/v1/agents/templates/{id}/run` (MacroAI / Video Studio hazırlığı). Bu
  projelerde kod değişikliği yapılmadı.
- **Veritabanı**: `0005_agents` migrasyonu (`agents`, `agent_versions`, `agent_runs`).
- **Holdout v1**: 44 senaryo, geliştirmeden önce `a4d6552` ile donduruldu. Ayrıca `scripts/agent_holdout.py`,
  `agent_scenarios.py`, `agent_benchmark.py` ve `e2e_agents_ui.py`.
### Düzeltildi
- **Olgusal sorunun kod sorusu sanılması** (Phase 7.1 açık sorunu), genel kuralla düzeltildi: dil adı + olgu
  sorusu ("JavaScript'i kim yarattı?") artık `code` niyeti vermez.
- **Kesin tam sayı aritmetiği** (holdout a1-17 sonrası): 60 basamağı aşan tam sayı ifadeleri (`2^200`) artık
  hesaplanıyor. 41–60 basamaklı sonuçlar (`7^50`) da 40 anlamlı basamağa sessizce yuvarlanmıyor; tam sayı
  ifadeleri kesin hesaplanıyor (sınır: 20.000 basamak).
- **"Asalların toplamı kaç?"** artık asal **sayısını** değil **toplamını** veriyor: açık toplama sözcüğü "kaç"
  sözcüğünden önce gelir.
- **Model çağrısı sayımı**: zaman aşımı/iptal ile biten görevlerde başlamış model çağrısı artık sayılıyor.
- **Güvenlik denetimi önbellek izolasyonu** (Phase 7.1 açık sorunu): ön koşul deterministik hale getirildi (L1
  sorgusu). L3 kontrolü açık ön koşulla uygulanıyor; bob kontrolü gevşetilmedi.
### Değişmedi / bilinçli olarak yapılmadı
- Token sınırları yükseltilmedi; kota, üyelik ve ödeme yok; ücretli API ve bulut yok; yeni model indirilmedi.
- MacroAtlas ve Video Studio kodu değiştirilmedi. Colima ayarı CPU 4 / RAM 3 GiB / Disk 100 GB olarak kaldı.

## [0.7.1] — 2026-12-22 — Phase 7.1: Web araması kararlılığı ve sağlayıcı dayanıklılığı
### Düzeltildi
- **SearXNG ağ sorunu — kök neden kanıtlandı**: mevcut ağ yolu ECH (Encrypted Client Hello) içeren TLS el
  sıkışmalarını yanıtsız bırakıyor (DNS, TCP, IPv4/IPv6, MTU, TFO, ClientHello boyutu ve container farkı
  ölçümle elendi). Phase 7'deki "TLS parmak izi / paket incelemesi" tahmini düzeltildi.
  - `configs/searxng/sitecustomize.py` (salt okunur bağlanır, `AISTUDIO_SEARXNG_ECH=off` varsayılan) SearXNG'nin
    curl_cffi oturumlarında ECH'yi kapatır; SearXNG kodu değişmez. Genel ve haber araması bu ağda yeniden çalışıyor.
- **Arayüz**:
  - sağlayıcı hataları cevapta (sağlayıcı, kod) başına tek satır; kaynak panelinde tekrar edilmez;
  - araştırma aşamasında durdurulan cevapta "Araştırma durduruldu." + "Üretim durduruldu." tekrarı kaldırıldı;
  - kaynak bulunamayan L4 cevaplarında "Web kaynaklı" rozeti yerine "Web araması · kaynak yok";
  - her kaynakta tür etiketi (Haber / Web / Ansiklopedi / Akademik / Resmî belge); akademik kaynaklar haber gibi
    gösterilmez;
  - tüm sağlayıcılar kesintideyse anlaşılır açıklama ("Web araması şu anda kullanılamıyor … birkaç dakika sonra").
### Eklendi
- **Sağlayıcı dayanıklılığı** (`backend/research/resilience.py`): sağlayıcı başına devre kesici
  (closed/open/half_open; 429/403 için uzun açık kalma), durum takibi (gecikme, son başarı/hata), kaynak türüne göre
  zincir ve kontrollü fallback (web: SearXNG → Wikipedia; haber: SearXNG → GDELT), iptal denetimi.
- **GDELT DOC 2.0** haber yedeği (anahtarsız, ticari kullanım serbest, atıf zorunlu; 5 sn'de 1 istek).
- **Ücretli arama adaptörü arayüzü** (`PaidSearchAdapter`) — **kapalı**, uygulanmadı, hiçbir zincirde yok.
- Yönetici uçları: `POST /api/v1/research/providers/{ad}/probe|reset`; `research/status` → `breakers`, `chains`,
  `paid_search`.
- **Tool Registry ekranı** (`#/tools`): araçlar, açıklama, sağlık denetimi, aç/kapat (yönetici), yetkiler, sınırlar,
  son çalışma sonucu, çağrı/hata/zaman aşımı; web arama sağlayıcılarının devre durumu, test ve sıfırlama.
- **MCP ekranı** (`#/mcp-store`, yalnızca yönetici): sunucular, bağlantı testi, araç keşfi, araç bazında aç/kapat,
  yetkiler, onay kutulu kayıt, iki adımlı silme, izolasyon durumu.
- `ToolRegistry.last` — son çalışma sonucu (yalnızca durum/kod/süre/zaman; girdi/çıktı/kullanıcı yok).
- **İzolasyon arayüzü** (`backend/tools/isolation.py`): macOS `sandbox-exec` uygulaması + Linux/diğer için
  "kullanılamaz" (MCP çalışmaz); Linux için bubblewrap/nsjail/container yol haritası MCP_GUIDE'da.
- **Kritik bellek baskısı**: araştırma cevap aşamasında model çağrılmaz (kaynak parçaları verilir,
  `memory_stop`); MCP aracı yeni süreç başlatmaz (`memory_critical`).
- **SEC**: `AISTUDIO_SEC_USER_AGENT` biçim denetimi ("Ad Soyad eposta@alanadi"; yer tutucular reddedilir);
  geçersizse XBRL kapalı kalır ve not bunu söyler; değer hiçbir yanıtta görünmez.
- Testler: `tests/backend/test_resilience.py`, `apps/frontend/src/test/ToolsPages.test.tsx`;
  `research_holdout_v2` (49 senaryo, düzeltmelerden önce `4494a28` ile donduruldu);
  `scripts/research_eval_v2.py` (chat/fault/api/cancel/mock türleri; gerçek ve mock ayrı).

## [0.7.0] — 2026-12-22 — Phase 7: Web araması (L4), Tool Registry, MCP
### Eklendi
- **Temel internet araştırması (L4)** — `backend/research/`:
  - ihtiyaç tespiti; kategoriler: kişi, akademik, iddia, güncel, şirket, SEC dosyası, URL okuma, derin istek → sınırlı;
  - sağlayıcılar: yerel SearXNG, Wikipedia, arXiv, Crossref, SEC EDGAR efts;
  - SSRF korumalı sayfa okuyucu, trafilatura ile metin çıkarma, robots.txt;
  - kullanıcıya özel TTL önbellek, bütçeler, iptal;
  - kaynaklı cevap ve atıf/URL/sayı doğrulaması (`answer.finalize`).
- **Sohbet ayarı "Web araması"**: auto (arayüz varsayılanı) / always / off.
  - Arayüzde açma/kapama çipi, durum metinleri, kaynak paneli, sağlayıcı hataları, durdurma düğmesi.
  - L4 cevaplarında "Web kaynaklı" rozeti.
  - API ve servis istemcileri için varsayılan davranış değişmedi.
- **Tool Registry** (`backend/tools/registry.py`): 7 yerleşik araç (Calculator, Mathematics Engine, MacroAtlas
  Financial Data, Web Search, Web Page Reader, Academic Search, SEC Filing Search). Şema/yetki/sınır/zaman aşımı
  denetimi, hata yalıtımı, sağlık; `/api/v1/tools*` uçları.
- **MCP istemcisi** (resmî SDK `mcp==2.4.0`):
  - onaylı kayıt, keşif, şema doğrulama, sağlık, zaman aşımı, iptal, aç/kapat;
  - macOS sandbox-exec içinde çalışma (ağ ve yazma yok), yasak başlatıcılar;
  - zararsız yerel demo sunucusu (`backend/mcp_servers/demo_server.py`); `/api/v1/mcp/servers*` uçları (yönetici).
- **Yeni scope** `tools:use` (yalnızca `user` rolüne eklendi). **Migration** `0004_web_search`.
- **MacroAtlas finans önbelleği tazeliği**: yeni başarılı veri yüklemesi algılanınca (≤60 sn'de bir
  `/api/v1/health/data`) eski veri kayıtları silinir. Katalog ve lisans kayıtlarına dokunulmaz.
- **Testler ve betikler**:
  - `test_research.py` (132), `test_tools_mcp.py` (39), `test_finance_freshness.py` (6);
  - `research_dataset_v1` (dev 32 + 4 kullanıcı senaryosu);
  - `research_holdout_v1` (32, motor yazılmadan önce `9314713` ile donduruldu);
  - `scripts/research_eval.py`, `scripts/e2e_research_ui.py`, `scripts/searxng_service.py`.
- **Belgeler**: WEB_SEARCH_GUIDE, TOOL_REGISTRY_GUIDE, MCP_GUIDE; lisanslar (THIRD_PARTY_LICENSES).
### Düzeltildi (geliştirme ve holdout sırasında bulunanlar)
- Parantez içeren kaynak URL'leri (ör. Wikipedia "2_(sayı)") doğrulamada kesilip siliniyordu.
- Cümle başındaki tek kelime ("İki cümleyle…") özel ad sayılıp gereksiz araştırma tetikliyordu.
- Türkçe akademik konu sorularında İngilizce sorgu yeniden yazımı atlanıyordu.
- Yanıt metnine sızan sohbet şablonu belirteçleri (`<|im_start|>`) temizlenmiyordu.
- MCP zaman aşımı `ExceptionGroup` içinde `mcp_error` olarak sınıflanıyordu.
- SEC efts aralıklı 500 hatası: tek, 1 sn gecikmeli yeniden deneme eklendi (429/403 denenmez).
- Yıl içeren genel mekanizma soruları ("Why do … in 2024?") gereksiz yere araştırmaya gidiyordu.
### Değişti
- `VERSION = 0.7.0`. Router: L4 "Basic web research (sourced)" uygulandı. L5/L6 hâlâ planlı ve "tamamlandı" diye
  gösterilmez.
- SearXNG yapılandırması: brave → bing news; wikipedia motoru çıkarıldı (`contact_url` istiyor; Wikipedia
  doğrudan sorgulanıyor). `secret_key` yenilendi. `searxng_service.py` ağ değişikliğinde DNS kaymasını algılıyor.

## [0.6.2] — 2026-12-22 — Phase 6.2: Matematik motoru, veri kurtarma, kaynak verimliliği
### Eklendi
- **Deterministik matematik motoru** (`backend/calc/mathx.py`, `backend/router/math_intents.py`):
  - eval/exec yok; `int` ve `Fraction` ile kesin aritmetik; işlemden önce sınır denetimi; 3 sn süre sınırı; en fazla 2 eşzamanlı ağır hesap.
  - İşlemler: asallar, asal sayma/asallık, çarpanlara ayırma, bölenler, EBOB/EKOK, faktöriyel, kombinasyon/permütasyon, Fibonacci, aritmetik/geometrik diziler, toplamlar, sıralama, frekans, istatistik, büyük üs.
  - Takip soruları ("bunların toplamı", "tersten yaz") konuşma durumundaki son tanıma uygulanır.
- **Uçlar:** `POST /api/v1/math/items` (sayfalama), `POST /api/v1/math/export` (TXT/CSV). Durumsuz yeniden hesap; `inference:generate` scope'u gerekir.
- **Sohbet arayüzü:** `MathResult` bileşeni. Eleman sayısı, hesap süresi, "dil modeli kullanılmadı" etiketi, yaklaşık rozeti, 200'lük sayfalama, TXT/CSV indirme, kısaltma uyarısı.
- **Birim ve ölçü:** ikili önekler (KiB/MiB/GiB), bit, m³, cm³, cl, dl, cm², ft², ms ve knot eklendi. Hız dönüşümleri kesin oranla yapılıyor. Türkçe ölçek ekleri tanınıyor ("milyara", "milyonluk").
- **Test setleri:**
  - `math_holdout_v1` (52, motor yazılmadan önce `dca08f4` ile donduruldu)
  - `math_dataset_v1` (73)
  - `router_safety_v1` (32)
  - `scripts/queue_outage_eval.py` (20)
- **Betikler:** `scripts/math_eval.py`, `scripts/queue_outage_eval.py`.
- **MacroAtlas tarafı** (ayrı depo):
  - admission kuyruğu (6 aktif, 1 hızlı yol, 12 bekleyen, 20 sn, ziyaretçi başına 2; `queued` olayı; `queue_full` ve `service_busy` hataları, 11 dil)
  - haber beslemesi devre kesicisi
  - worker için `restart: unless-stopped`
  - log kapanışında `GREATEST(clock_timestamp(), started_at)`
- **Belgeler:** MATHEMATICS_ENGINE_GUIDE, DATA_RECOVERY_REPORT, RESOURCE_MANAGEMENT_GUIDE.
### Düzeltildi
- **Route olayı:** model akışında ilk `route` olayı yanlış seviye (L3) gösterebiliyordu; artık kesin seviye belirlendikten sonra gönderiliyor. Regresyon testi eklendi.
- **Matematik holdout ilk koşusunda bulunan 6 hata:** mh-16, mh-31, mh-38, mh-46, mh-50, mh-51.
  - `fmt_number` büyük sayılarda 500 hatası veriyordu.
  - Resolver matematik takip sorusunu ele geçiriyordu.
- **Router güvenlik ilk koşusunda bulunan hatalar:**
  - Açık uçlu sorular ("ne zaman bitti?") hesap netleştirmesine düşüyordu.
  - "yükselirse" kalıbı tanınmıyordu.
  - Süre sayısı yüzde gibi okunuyordu.
- **Router benchmark (dondurulmuş) ile bulunan 6.2 regresyonları** (ilk 6.2 koşusu %93,8; düzeltme sonrası %95,3, 6.1 ile aynı):
  - gen-09: "Write a Python function … factorial" kod isteği matematik motoruna gidiyordu.
  - amb-04: "100 TL faizle ne olur?" netleştirme yerine modele gidiyordu.
- **MacroAtlas tarafı:**
  - Takılı 3 ingestion logu denetim notuyla kapatıldı.
  - `ingestion_logs_check` ihlali giderildi.
  - Durum ucu önbelleği kuyruk sayaçlarını düşürüyordu; düzeltildi.
### Değişmedi
- Token limitleri ve otomatik devam yok; "Devam et" mevcut mekanizmayla sunuluyor.
- Kimlik doğrulama, rate limit ve AI Studio servis hesabı limitleri (6 eşzamanlı, 300/dk) aynı.
- AI Studio'nun MacroAtlas üzerindeki rolü salt okunur (yeniden doğrulandı).
- Dondurulmuş setler ve önceki sonuç dosyaları değiştirilmedi.
- Router 128 soruda %95,31, finans holdout 62/64, sohbet dev 73/74, sohbet holdout 18/20: hepsi 6.1 ile aynı.

## [0.6.1] — 2026-12-22 — Phase 6.1: MacroAtlas gerçek uygulama entegrasyonu
### Eklendi
- **Son kullanıcı devri:**
  - yeni scope `users:delegate` (hiçbir rolün varsayılanında yok)
  - başlık `X-AI-Studio-End-User`: servis anahtarı + scope varsa sohbet/sorgu yollarında zorunlu; kullanıcı başına türetilmiş sahip kimliği (geçmiş, özel önbellek, tercihler ayrı)
  - hatalar: 400 `end_user_required` / `end_user_invalid`, 403 `end_user_not_allowed`
- **Yapılandırılmış finans sonucu sohbette:**
  - `done.message.meta.financial` ve `/api/v1/query` cevabında `structured.financial` / `structured.chart`
  - yalnızca motor sonucundan üretilir (`financial_view`); veri yoksa değer, grafik ve tablo null
- **Döngü önleme:** bağlayıcı `X-AI-Studio-Connector: finance` gönderir; `/api/v1/assistant/*` yolları izin listesine hiçbir zaman girmez.
- **Betikler:**
  - `scripts/finance_data_audit.py`: bağımsız veri doğruluk denetimi (120 kontrol)
  - `scripts/macroatlas_assistant_e2e.py`: 65 gerçek entegrasyon senaryosu
  - `scripts/macroatlas_assistant_perf.py`: katman gecikmesi, model kaçınma, eşzamanlılık 1/4/8/16, bellek koruması
  - `scripts/macroatlas_stack.py`: durum / sıralı başlatma / durdurma; Video Studio'ya dokunmaz
- **MacroAtlas tarafı** (ayrı depo, `feature/ai-studio-assistant`):
  - `assistant` API modülü
  - web sohbet ekranı ve BFF (11 dil)
  - FX 500 düzeltmesi
  - OpenAPI tiplerinin yeniden üretimi (yalnızca ekleme)
  - belgeler: `docs/assistant/ai-studio.md`
### Düzeltildi
- **Takip soruları:** kendi varlığını taşıyan takip sorusu ("Peki euro kaç TL?") artık netleştirme yerine L2'de cevaplanıyor.
- **Hesap makinesi kaçırması:** "Almanya büyüme oranı nedir?" ve "ABD 10 yıllık tahvil faizi nedir?" gibi değersiz gösterge soruları L1 hesap makinesine düşmüyor.
- **Eski yıllar:** 1950 öncesi yıllar ("Türkiye'nin 1850 enflasyonu") tanınıyor. Önceden en son değer dönüyordu; artık "veri yok".
### Değişmedi (regresyon)
- Dondurulmuş setler: finans dev 192/192, finans holdout 62/64 (Phase 6 düzeltme sonrası ile aynı; bağımsız ilk koşu 61/64 kayıtlı kalır), router 128 soruda %95,31 (aynı 6 beklenen `data_required` maddesi).
- Önceki sonuç dosyaları değiştirilmedi.

## [0.6.0] — 2026-12-22 — Phase 6: MacroAtlas Fast Response Engine
### Eklendi
- **Finans motoru** (`backend/finance/`):
  - Akış: niyet → varlık → veri sorgusu → doğrulama → hesap → cevap.
  - Basit veri sorularında dil modeli çağrılmaz.
  - Değer yoksa `unavailable` / `planned` / `provider_error` döner ve sayı üretilmez.
  - Bayat veri "güncel" diye sunulmaz (`stale` + uyarı).
- **MacroAtlas bağlayıcısı** (`connectors/macroatlas.py`):
  - Yalnızca loopback, yalnızca GET ve izin listesindeki yollar; yönlendirme ve ortam proxy'si yok; en fazla 4 MB cevap.
  - Hatalar tür olarak ayrılır (DataNotFound / ProviderUnavailable / ProviderTimeout / ResponseTooLarge).
  - Gerçek şema canlı OpenAPI ve MacroAtlas kodundan okundu; uydurulan uç nokta yok.
- **Önbellek:** bellek içi, veri türüne göre TTL, singleflight, LRU 512. Kalıcı kopya yok.
- **Varlık çözümleme (TR/EN):** ülke, merkez bankası, para birimi, emtia, endeks, kripto, hisse ve gösterge. Ticker çakışmasında (GOLD/SLV/GLD) netleştirme istenir. Türkçe noktasız ı ile ilgili hata giderildi.
- **Hesaplar:** mevcut `backend/calc/finance.py` sarmalanır (motor yeniden yazılmadı):
  - getiri, CAGR, oynaklık, en büyük düşüş, korelasyon
  - DCA (MacroAtlas simülatörü + bağımsız kontrol)
  - reel getiri ve döviz bazlı getiri
  - Başlangıç/bitiş değerleri ve varsayımlar her zaman gösterilir.
- **Doğrulanmış Gemma açıklaması** (isteğe bağlı): kaynakta olmayan sayıyı veya yatırım tavsiyesini içeren açıklama reddedilir.
- **API:**
  - `POST /api/v1/finance/query`, `/query/stream` (SSE)
  - `GET /finance/health|sources|intents`
  - `POST /finance/cache/invalidate` (yönetici)
  - Yeni scope: `data:read`.
- **Query Router L2:** finans sorusu sohbet ve `/api/v1/query` içinde L2'de gerçek veriyle cevaplanır. Bağlamdan çözülen takip soruları ("Peki euro?") desteklenir.
- **Arayüz:** Financial Assistant sayfası:
  - kaynak, gözlem tarihi, tazelik, hesap ve varsayımlar
  - yalnızca gerçek veriden SVG grafik; lisans izin veriyorsa CSV
  - MOCK rozeti
- **SDK 0.6.0:** Python `finance_query/stream/health/sources/intents` · TS `financeQuery/financeStream/...`. Yeni örnek: `sdk/python/examples/macroatlas_finance_backend.py`; TS MacroAtlas örneği finans uç noktasına geçirildi.
- **Değerlendirme:**
  - dev seti 192 senaryo (`finance_dataset_v1`)
  - holdout 64 senaryo (`finance_holdout_v1`): motor kodundan önce yazıldı ve hash'le donduruldu
  - `scripts/finance_eval.py`, `scripts/finance_api_check.py`, `scripts/finance_benchmark.py` (7 profil × 1/2/4/8/16)
- **Yardımcı:** `scripts/macroatlas_readonly_api.py` — MacroAtlas API'sini salt okunur DB rolüyle yerelde çalıştırır. MacroAtlas dosyalarına yazmaz.
- **Güvenlik kontrolü:** 16 finans maddesi eklendi (toplam 130). Gizli bilgi taraması `storage/run`'ı da kapsıyor.
- **E2E:** Financial Assistant ekranı ve gerçek veri kontrolü eklendi (22 madde).

### Düzeltildi (Phase 6 regresyon turunda bulunanlar)
- **Yönetici anahtarları `data:read` almıyordu.** `create_key`, yöneticinin DB'deki eski scope listesini kopyalıyordu. Artık `to_principal` ile aynı kural uygulanır: yönetici bütün scope'lara sahiptir. Test: `test_admin_key_gets_scopes_added_after_admin_record`.
- **GSYH birimi:** MacroAtlas `GDP_NOMINAL_USD` değerini `scale=1e9` ile saklıyor. Ölçek uygulanmadığı için Türkiye GSYH'si "1.141,24 USD" görünüyordu; doğrusu 1,14 trilyon USD. Bağlayıcı artık ölçeği uyguluyor. Değerlendirici de ölçeği yok saydığı için hatayı yakalayamamıştı; o da düzeltildi.
- **Genel bilgi sorusu fiyat sanılıyordu:** "What is the chemical symbol for gold?" altın fiyatı olarak cevaplanıyordu (router gen-02/rep-08/sim-07). Kimya/sembol/element gibi finansal olmayan ipuçları artık eleniyor.
- **Kullanıcının verdiği değerler kur sorusu sanılıyordu:** "100 dolarlık varlık 150 dolara yükseldi." gibi ifadeler bağlamsal hesap akışını bozuyordu (sohbet ctx-01/05/08/09, topic-01, edit-02, temp-03). Yıl, tarih günü, göreli dönem ve vade dışında iki veya daha fazla sayı varsa veri çekilmez.
- **Sohbet akışı kesiliyordu:** finans L2 cevabındaki `source` alanı sözlük, `ResponseMeta.data_source` ise metin bekliyordu (`ValidationError`). Artık `source_label()` ile metne çevriliyor.
- **Financial Assistant sayfası:** hata yokken metni "null" olan bir hata bandı gösteriyordu (gerçek Chrome E2E'de bulundu). Vitest eklendi.
- **Kısa İngilizce sorular Türkçe cevaplanıyordu** ("Germany GDP 2023"): dil dedektörü `unknown` döndürüyordu.
- Holdout ilk koşusunda bulunan "sonraki" / "after" ile yıl hatası (fh-43) düzeltildi. Holdout bu bakımdan artık bağımsız değil (TEST_REPORT).

### Değişti
- `VERSION = 0.6.0`. Finans varsayılan olarak açık (`AISTUDIO_FINANCE_ENABLED=0` ile kapatılır). Yeni ayarlar: `AISTUDIO_MACROATLAS_URL`, `AISTUDIO_MACROATLAS_TIMEOUT`.
- `router/intents.py`: niteliksel açıklama soruları ve koşul kipi fiilleri (artarsa / çıkarsa / düşerse).
- Router benchmark'ındaki `dat-01…06` ile sohbet `single-06`, finans katmanından önce `data_source_required` beklentisiyle yazılmıştı. Artık kaynaklı gerçek veriyle L2'de cevaplanıyorlar (amaçlanan davranış değişikliği). Dondurulmuş veri setleri değiştirilmedi.

## [0.5.1] — 2026-12-22 — Phase 5.1: kimlik doğrulama entegrasyonu ve arayüz kararlılığı
### Kök neden
- Genel Bakış'taki "Backend'e ulaşılamıyor: Kimlik doğrulama gerekli" hatası, Phase 4 paketiyle açılıp kimlik doğrulama açıldıktan sonra hiç yenilenmemiş bir sekmeden geliyordu. `request_logs` bunu gösteriyor: yoklamalar `auth=missing` ile 401 aldı, `/auth/me` hiç çağrılmadı. Eski paket her hatayı "ulaşılamıyor" olarak gösteriyordu.
- Güncel paket aynı durumda giriş ekranına yönlendiriyor (gerçek Chrome'da yeniden üretildi). Ek olarak bulunan gerçek kusurlar aşağıda düzeltildi.

### Düzeltildi
- **Hata sınıflandırması** (`lib/errors.ts`, `ErrorBanner`). Her hata türü ayrı gösterilir:
  - bağlantı hatası (fetch hatası veya proxy'nin JSON zarfsız 502/503/504 yanıtı)
  - 401 → giriş ekranı
  - 403 yetki
  - 429 (`Retry-After` saniyesiyle)
  - sunucu 5xx
  - diğer 4xx
- Hata sınıflandırmasının ekranlara uygulanması:
  - Genel Bakış, Sistem İzleme (önceden hiç hata göstermiyordu), Model Kütüphanesi, Benchmark, Query Router, Sohbet, API Studio ve giriş ekranı aynı sınıflandırmayı kullanır.
  - Backend kapalıyken eski ölçümler canlıymış gibi gösterilmez (N/A).
- `apiStudio.openapi` ham `fetch` yerine oturumlu `apiFetch` kullanır. Bütün API yardımcıları tek bir `errorFromResponse` üzerinden hata üretir.
- Uygulama kapısı (`App.tsx`):
  - Backend kapalıyken giriş ekranı değil bağlantı ekranı gösterilir ve bağlantı geri gelince kendiliğinden toparlanır.
  - Oturum düşerse "Oturumunuz sona erdi" bilgisi verilir.
  - Sekme görünür olunca veya odaklanınca oturum yeniden doğrulanır.
  - Süre dolum anında yönlendirme yapılır.
  - Giriş/çıkış sekmeler arasında eşitlenir (BroadcastChannel; yalnızca olay adı taşınır, jeton taşınmaz).
- Açık sekmede açılan giriş bağlantısından sonra sayfa durumu güncellenmiyordu (yalnızca fragment değişen gezinme) → düzeltildi.
- Yanlış parola "Oturum gerekli" yerine sunucunun "Kullanıcı adı veya parola hatalı" mesajını gösterir.
- Başlatıcı (`AI Studio.command`):
  - Çalışan backend süreci kaynak kodundan eskiyse yalnızca kendi sürecini yeniden başlatır.
  - Göreli yolla başlatılmış kendi süreçlerini çalışma dizininden tanır (durdurucu da aynı şekilde).
  - `.env` içinde eski `AISTUDIO_AUTH_DISABLED` varsa uyarır.

### Eklendi
- **Bayat paket uyarısı** (`lib/freshness.ts`): sunucudaki `index.html` farklı bir ana betik yüklüyorsa "yeni sürüm — Yenile" bandı gösterilir.
- **Kendi parolanı belirleme:** `POST /api/v1/auth/password` ve Ayarlar → Hesap.
  - Yalnızca tarayıcı oturumu ve CSRF ile çalışır; API anahtarıyla 403 döner.
  - Parola varsa mevcut parola istenir; yanlış denemeler sınırlanır.
  - Kimliğin diğer oturumları kapanır, istek sahibine yeni oturum verilir.
  - `/auth/me` artık `has_password` ve `session_expires_at` döndürür.
- **Geçici test hesapları** (`scripts/temp_accounts.py`):
  - Güvenlik kontrolü, API/sohbet/router benchmark'ları, SDK uyumluluğu ve gerçek model testleri her koşuda kendi `tmp-*` hesap ve anahtarlarını açar; anahtarlar yalnızca bellekte tutulur.
  - Çıkışta (normal, hata, SIGINT/SIGTERM) hepsi iptal edilir.
  - Çöken koşuların kalıntıları 6 saat sonra süpürülür.
- **Gerçek tarayıcı E2E** (`scripts/e2e_phase5_1.mjs`): 21 senaryo, gerçek oturum, kimlik doğrulama baypası yok.

### Kaldırıldı / değişti
- `AISTUDIO_AUTH_DISABLED` ortam değişkeni kaldırıldı. Normal çalışma zamanında kimlik doğrulama kapatılamaz. Kimliksiz çalışma yalnızca test kodunda `Settings(auth_required=False)` + loopback ile mümkündür ve bu yol açılışta uyarı olayı yazar.
- `scripts/phase5_accounts.py` artık hesap üretmez; yalnızca eski Phase 5 test kayıtlarını doğrulayarak temizler (varsayılan kuru çalıştırma, `--apply`).
- `api_benchmark.py` kalıcı `bench-api` hesabı yerine her koşuda geçici `tmp-apibench-*` hesabı açar ve sonunda kapatır.

### Temizlik
- 8 etkin Phase 5 test anahtarı iptal edildi; 7 test hesabı (`test-alice`, `test-bob`, `test-macroatlas`, `test-video-studio`, `test-client`, `test-limited`, `bench-api`) devre dışı bırakıldı. `storage/secrets/phase5_test_keys.json` silindi. Yönetici hesabı ve kullanıcı verileri korundu.

## [0.5.0] — 2026-12-21 — Phase 5: API Gateway, kimlik doğrulama ve Universal SDK
### Eklendi
- **Kimlik doğrulama** (`backend/auth/`, ADR-0019/0020):
  - API anahtarları `ais_<kid>_<gizli>` biçimindedir. Saklanan değer HMAC-SHA256 (pepper) + son 4 karakterdir. Değer yalnızca bir kez gösterilir.
  - İptal, döndürme (grace) ve süre dolumu desteklenir.
  - Arayüz için sunucu tarafı oturum: HttpOnly + SameSite=Strict çerez, double-submit CSRF, Origin ve Sec-Fetch-Site denetimi.
  - Tek kullanımlık giriş bağlantısı (`#login=`). İsteğe bağlı parola (stdlib scrypt).
  - CLI: `python -m backend.auth.cli`.
- **Yetki:** 11 scope, merkezî yetki tablosu, tek `gate` bağımlılığı. Eşleşmeyen yol varsayılan olarak `system:admin` ister. Roller: admin, user, service, client.
- **Kiracı izolasyonu** (ADR-0021): kiracı kimlikten türetilir; `X-Tenant-ID` yetki vermez. Kiracıya göre kapsamlanan alanlar: sohbetler, işler, kullanım, router önbelleği, KV önbelleği, üretim iptali.
- **Hız limitleri ve bütçeler** (ADR-0022):
  - RPM, TPM, eşzamanlılık, günlük token ve kuyruk limitleri. 429 yanıtı `Retry-After` içerir.
  - Başarısız kimlik doğrulama ve parola denemeleri sınırlanır.
  - Uygulama profilleri: admin, general, macroatlas, video_studio (`configs/api_profiles.json`), kimlik başına limit geçersiz kılma.
  - Limit aşımı sessizce kırpılmaz; 400 döner.
- **OpenAI uyumlu API** (ADR-0023):
  - `/v1/models` ve `/v1/chat/completions` (stream ve non-stream, usage, cached_tokens, bağlantı kopunca iptal, Idempotency-Key).
  - Desteklenmeyen parametre → 400. Planned uç noktalar → 501.
  - Resmî Python ve JS istemcileriyle test edildi.
- **Native API v1 eklemeleri:**
  - `/auth/*`, `/keys`, `/principals`, `/profiles`, `/limits`, `/usage`, `/usage/all`, `/capabilities`.
  - `/jobs` (arka plan işleri). `Idempotency-Key` desteği.
  - Yanıt başlıkları: `X-Correlation-ID`, `X-AIStudio-API-Version`.
- **Gözlemlenebilirlik:** `request_logs` ve `route_logs` tablolarına kiracı, principal, uygulama, key_id, auth yöntemi, trafik (live/benchmark), correlation_id ve gate_ms eklendi (göç `0003_auth`, yedekli).
- **Python SDK** (`sdk/python`, yalnızca httpx) ve **TypeScript SDK** (`sdk/typescript`, bağımlılıksız):
  - tipli yanıtlar ve hatalar, akış ve iptal
  - güvenli yeniden deneme (otomatik Idempotency-Key)
  - TS SDK tarayıcıda anahtar kabul etmez
  - MacroAtlas backend örneği
  - Yayınlanmadı.
- **Arayüz:** giriş ekranı, hesap ve çıkış. **API Studio** 9 sekmeden oluşur: genel bakış, uç noktalar, anahtarlar, profiller, istek test aracı, kullanım, limitler, SDK, dokümantasyon. SDK sayfası eklendi.
- **Betikler:**
  - `phase5_accounts.py`: test hesapları.
  - `security_check.py`: gerçek sunucu güvenlik kontrolü, 115 madde.
  - `api_benchmark.py`: 1–16 eşzamanlılık, bellek korumalı.
  - `sdk_compat.py`.
  - `browser_check.mjs`: sistem Chrome'u ile headless doğrulama.
- **Bağımsızlık testi:** `tests/real_model/test_phase5_offline.py` dosyası, `sandbox-exec` ağ engeli altında tam API yığınını test eder.
- **Bağlam çözümleyici** (ADR-0025): varlık farkındalıklı çözümleme (`backend/conversation/entities.py`), h-17 düzeltmesi. Yeni doğrulama seti `chat_context_val_v1` (90). Dondurulmuş bağımsız holdout `chat_holdout_v2` (40).
- ADR-0019 … ADR-0025, `docs/AUTHENTICATION_GUIDE.md`, `docs/SDK_GUIDE.md`.

### Değişti
- **Kimlik doğrulama artık zorunlu** (kırıcı değişiklik). Phase 1–4 yolları ve yanıt biçimleri aynı kaldı. Geliştirme modu yalnızca loopback ve `AISTUDIO_AUTH_DISABLED=1` ile açılır.
- Benchmark ve regresyon betikleri anahtarla çalışır. Benchmark trafiği `traffic=benchmark` olarak ayrılır.
- Gerçek model testleri yönetici anahtarı kullanır. Phase 4 bağımsızlık betikleri motor testi olduğu için yerel geliştirme modunda çalışır.
- Gezinme menüsündeki "Security" öğesi Phase 7'ye taşındı (kimlik ve anahtar yönetimi API Studio'da).
- Sürüm 0.5.0.

### Düzeltildi
- **h-17** (Phase 4 holdout): yeni varlık ("Peki gümüş…") artık önceki varlığın verisiyle hesaplanmıyor.
- **Bağlam çözümleyici performansı:** sözlük kökleri bir kez katlanıyor ve token başına önbelleğe alınıyor. Çözümleyici p50 7,3 → 0,62 ms, 30 turda 42 → 1,9 ms. Davranış değişmedi (2.251 metin ve 502 senaryoda eski sürümle birebir eşit).
- **Kaba kuvvet sınırı** artık geçerli anahtarları kilitlemiyor. Önceden yerelde aynı IP'yi paylaşan hatalı bir istemci tüm istemcileri 60 saniye kilitleyebiliyordu.
- İzinsiz Origin + API anahtarı artık **GET** isteklerinde de 403 alıyor.

## [0.4.0] — 2026-12-21 — Phase 4: AI Chat & Conversation Engine
### Eklendi
- **Conversation Engine** (`backend/conversation/`). Her mesaj Query Router'dan geçer: bağlam → çözümleyici → L0/L1/L2/L3 → cevap → kayıt. Çıkarım kodu yeniden yazılmadı; router'a `RouteOptions` ve `events()` eklendi.
- **Sohbet API'si** (`/api/v1/conversations/*`, `/api/v1/chat/*`):
  - oluşturma, geçmiş, arama, yeniden adlandırma, sabitleme, arşiv, silme
  - mesaj gönderme, düzenleme (revizyonlu), yeniden üretme, devam, iptal
  - dışa aktarma: TXT/MD/JSON; PDF/DOCX Planned (501)
  - tercihler, modlar, istatistik, entegrasyon sözleşmesi
- **Akış:** SSE olayları `user_message`, `assistant_message`, `notice`, `route`, `queued`, `start`, `delta`, `done`, `error`.
  - Aynı sohbette eşzamanlı istek 409 döner.
  - Bağlantı koparsa mesaj `interrupted` olarak saklanır; açılışta yarım kalan mesajlar kurtarılır.
- **Modlar:** Auto (varsayılan), Fast (≤384 token + kısa sistem istemi), Advanced (≥1024, ≤4096). Research: Planned (422, sahte araştırma yok).
- **Bağlam yönetimi** (ADR-0016):
  - token bütçeli pencere, yakın + ilgili tur seçimi, kırpma uyarısı
  - özetleme yok, her mesajda model çağrısı yok
  - sohbet başına KV kapsamı `conv:<id>:<epoch>`; düzenleme, yeniden üretme ve model/mod/sistem değişikliğinde geçersiz kılınır
- **Bağlama duyarlı yönlendirme** (kural tabanlı, model yok): önceki sayılar, varlık/şirket seçimi, zamirler, tarih aralıkları, düzeltmeler ("25 değil 30"), devam soruları. Para birimi uyuşmazlığı veya belirsiz varlık durumunda açıklama istenir; konu değişince model kullanılır.
- **Cevap metadata'sı** (`ResponseMeta`, schema_version 1): istek/sohbet/mesaj kimliği, istenen/gerçek rota, model, önbellek, token, backend TTFT, üretim/toplam/kuyruk/router/bağlam süreleri, bitiş nedeni, veri kaynağı ve zaman damgası. Arayüzde isteğe bağlı gösterilir; chain-of-thought gösterilmez.
- **SQLite depolama:** sohbetler, ayarlar, mesajlar, revizyonlar, metadata, tercihler. Geçmiş kaydı kapatılabilir; geçici sohbetler veritabanına yazılmaz. Silme mesajları, metadata'yı, önbelleği ve KV'yi de siler.
- **Şema göç yürütücüsü** (ADR-0014): `schema_migrations`, up/down. Satır içeren veritabanında göçten önce online yedek alınır. Canlı veritabanı yedeklendi ve göç edildi; hiçbir veri silinmedi.
- **Principal modeli** (ADR-0015):
  - loopback dışı → 403
  - yabancı `Origin` ile durum değiştiren istek → 403
  - `X-Tenant-ID` yalnızca workspace etiketidir
  - başkasının sohbeti → 404
- **Sohbet arayüzü** (`/chat`):
  - sohbet listesi: arama, sabitleme, arşiv, yeniden adlandırma, silme, geçici sohbet
  - mesaj işlemleri: düzenle, yeniden üret, kopyala, durdur, devam et
  - güvenli markdown, kod vurgulama ve kopyalama, tablo, KaTeX matematik
  - mod ve model seçimi, sıcaklık, top-p, max token, bağlam bütçesi
  - metadata paneli, TR/EN, koyu/açık tema, mobil yerleşim, klavye kısayolları, ARIA etiketleri
  - 50 ms akış tamponu; görünür TTFT ve render süresi ölçümü
- **Entegrasyon hazırlığı** (ADR-0017): `client=macroatlas|video_studio`, `character_id`, `structured_answer`. `realtime` önceliği yalnızca video_studio için. Diğer projelere dokunulmadı.
- **Değerlendirme:**
  - `chat_dataset_v1`: 74 senaryo, 18 kategori
  - `chat_holdout_v1`: 20 senaryo, dondurulmuş SHA-256
  - `ChatEvalRunner`: gerçek HTTP/SSE
  - `scripts/chat_benchmark.py`: gerçek model
- `scripts/research/perf_regression_phase4.py`: Phase 3'teki −%7 hız düşüşünün araştırması (A/B/C yolları, koşul kaydı).

### Değişti
- `GenerateRequest.kv_scope`, `ModelEngine.invalidate_kv()`, `kv_resets` sayacı. Sağlayıcı tabanında varsayılan `reset_prompt_cache`.
- CORS'a PATCH eklendi. Router istatistiklerinde `source=chat`.
- Sürüm 0.4.0.

### Bağımlılıklar
- Yeni: `katex` 0.19.1 (MIT). Geçişli: `commander` 15.1.0 (MIT; tarayıcı paketine girmez).
- Python tarafında yeni bağımlılık yok.

## [0.3.0] — 2026-12-21 — Phase 3: Intelligent Query Router & Fast Response Engine
### Eklendi
- **Query Router** (`/api/v1/query`, SSE destekli). Seviyeler:
  - L0 tam önbellek, L1 deterministik hesap, L2 veri (arayüz hazır; gerçek kaynak yok), L3 yerel model
  - L4–L6 Planned
  - Sınıflandırma kural tabanlı; LLM kullanılmaz
- **Metin çözümleme:** TR/EN dil tespiti; sayı (TR/EN ayraçları, bin/milyon), yüzde, para birimi, tarih ve birim çıkarımı; güven puanı.
- **Hesap motoru** (`backend/calc`): eval yerine kendi ayrıştırıcısı; Decimal; doğrusal denklem. Kapsam:
  - yüzde, bileşik/basit faiz, CAGR, bileşik büyüme
  - reel getiri ve enflasyon düzeltmesi, tarihsel getiri, DCA
  - ortalama, medyan, standart sapma, korelasyon, finansal oranlar
  - tarih farkı ve tarih ekleme, birim ve kur dönüşümü
- **Belirsiz sorgular:** tahmin yerine eksik bilgi istenir. Gerçek veri gerektirenler `data_source_required` döner, değer uydurulmaz.
- **Financial Intent Registry** (14 niyet) ve L2 `DataSource` arayüzü. Mock veri `is_mock` ile işaretlenir; bayat veri sunulmaz.
- **Önbellek motoru:**
  - kapsam/sürüm/parametre içeren anahtar, TTL, LRU
  - kişiye özel cevap izolasyonu
  - zamana duyarlı sorular önbelleğe alınmaz
  - istek birleştirme, geçersiz kılma, istatistik
  - semantik önbellek yalnızca arayüz (Planned)
- **Uyarlanabilir token bütçesi:** kısa, liste, açıklama, kod, uzun profilleri. Kesilen cevap tamamlanmış sayılmaz; `/api/v1/query/continue` ile kontrollü devam.
- **Bağlama bağlı devam soruları** ("Peki 3 yıl olursa?") konuşma durumu üzerinden.
- **Zamanlayıcı:**
  - 5 öncelik sınıfı (realtime, interactive, background, benchmark, training)
  - sınıf başına kuyruk limiti
  - aging ile açlık önleme
  - token sınırında yüksek öncelikli üretime yol verme
  - bekleme süresi ölçümü
- **Kayıt ve gözlem:** `route_logs` tablosu (soru/cevap metni yok). `/api/v1/router/stats`, gerçek trafik, UI ve benchmark ayrı.
- **UI:** Query Router ekranı (metrikler, seviyeler, deneme kutusu, önbellek, son istekler, niyet kaydı, son router benchmark).
- **Benchmark ve araştırma:**
  - 128 soruluk dondurulmuş router veri seti
  - 40 soruluk ifade-çeşitlemesi (holdout) seti
  - `scripts/router_benchmark.py` (router ve "her şey modele" baseline karşılaştırması)
  - batching araştırması (1/2/4/8)
  - `yield_point` A/B ölçümü
- ADR-0008…0013.
### Değişti
- `/api/v1/metrics`: `cache_hit_rate` ve `llm_bypass_rate` artık gerçek API trafiğinden hesaplanıyor.
- `/api/v1/benchmarks`: `kind` filtresi eklendi (model, router, research, all); sıralama dosya değişiklik zamanına göre.
- Uyarlanabilir bütçe: "yalnızca sayı" istenen ama birden çok sayı içeren problemlerde tavan 192 değil 512 (`short-reasoning`). Router benchmark'ında p2-logic-04 kesildiği için eklendi.
- Sürüm 0.3.0 (`config.VERSION`, `pyproject.toml`, `package.json`).
- Batching araştırma betiği: verim ve doğruluk ayrı iş yükleriyle ölçülüyor. Karar ADR-0012: ertelendi, varsayılan kapalı.
### Düzeltildi
- Büyük harfli İngilizce sorgular Türkçe küçük harf kuralıyla bozuluyor ("WHAT IS" → "what ıs") ve önbellekte ıskalıyordu. Dile duyarlı `fold()` eklendi ve regresyon testi yazıldı. Hata router benchmark'ında bulundu.

## [0.2.0] — 2026-12-21 — Phase 2: Universal Model Engine
### Eklendi
- `ModelProvider` soyutlaması ve MLX-LM sağlayıcısı (mlx 0.33.0, mlx-lm 0.32.2 — yalnızca `.venv`).
- Salt okunur model keşfi: `configs/models.json` + `storage/models/`; yetenek, parametre sayısı, bağlam, kuantizasyon tespiti; GGUF tanıma (Planned); SHA-256 doğrulama.
- Video Studio'daki Gemma 4 E4B (4-bit MLX) yol referansıyla kaydedildi — kopya/taşıma/değişiklik yok.
- Model Engine: tek GPU thread'i, öncelik kuyruğu, birleşik yükleme, bellek koruması, uyarlanabilir keep-alive, otomatik yükleme, iptal, KV prompt cache, yapılandırılmış hatalar.
- API: `/models`, `/models/load|unload|discover`, `/models/{id}/health|memory-check|checksum`, `/generate` (SSE), `/generations/{id}/cancel`, `/engine`, `/benchmarks`.
- `generation_logs` tablosu (yalnızca sayılar, metin yok); `/metrics` çıkarım özeti.
- 39 soruluk tekrarlanabilir benchmark veri seti + puanlayıcı + `scripts/benchmark.py`; batching araştırma scripti.
- UI: Model Library, Benchmark Center; Overview'da gerçek model metrikleri.
- Gerçek model test takımı (opt-in) ve bağımsızlık testi.
### Düzeltildi
- Token/sn ortalamaları token-ağırlıklı hesaplanıyor (kısa istekler ortalamayı şişiriyordu).

## [0.1.0] — 2026-12-21 — Phase 0 + Phase 1
### Eklendi
- Phase 0: sistem keşfi, model envanteri, 38 deponun lisans/bakım analizi, mimari, ADR-0001…0005.
- Backend: FastAPI uygulaması; `/api/v1/health`, `/ready`, `/system`, `/metrics`, `/events`, `/settings`; OpenAPI `/api/docs`.
- Gateway: request-id, 1 MB gövde limiti, TrustedHost (DNS rebinding koruması), CORS allowlist, güvenlik başlıkları, yapılandırılmış hatalar.
- Gerçek sistem metrikleri (CPU, RAM, memory pressure, disk, swap, pil, süreç), istek telemetrisi (p50/p95/p99), sistem olayları.
- Frontend: React/TS/Vite/Tailwind; Overview, System Monitor, Settings; diğer 35 modül "Planlandı"; TR/EN; açık/koyu/sistem tema; responsive.
- `AI Studio.command` / `Stop AI Studio.command`.
### Düzeltildi
- psutil `cpu_percent(None)` thread'e özel durum tuttuğu için istek thread'lerinde CPU %0 görünüyordu → `cpu_times()` farkıyla hesaplanıyor (regresyon testi eklendi).
- Başlatıcı arayüz PID'i yerine ara bash sürecini kaydediyordu → `exec` ile düzeltildi.
