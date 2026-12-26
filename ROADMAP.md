# Yol Haritası

Durum etiketleri: Planned · In Progress · Implemented · Tested · Blocked. Her phase sonunda Türkçe rapor + gerçek testler; bir sonraki phase'e **kullanıcı onayıyla** geçilir.

| Phase | Kapsam | Durum |
|---|---|---|
| 0 | Keşif, model envanteri, açık kaynak/lisans araştırması, mimari, güvenlik modeli | **Tested** (belgeler) |
| 1 | FastAPI, React, SQLite, Settings, Dashboard, health, temel izleme, start/stop scriptleri, test altyapısı | **Tested** |
| 2 | Universal Model Engine: provider arayüzü, model keşfi, MLX-LM sağlayıcı, mevcut Gemma 4 entegrasyonu, load/unload, streaming, ilk gerçek benchmark'lar, Model Library (salt okunur) | **Tested** |
| 3 | Query Router: intent, deterministik yürütme, exact cache, model yönlendirme, bütçeler | **Tested** |
| 4 | AI Chat & Conversation Engine: arayüz, geçmiş, streaming, modlar, iptal/devam, bağlam yönetimi, metadata, dışa aktarma | **Tested** |
| 5 | API Gateway + SDK: auth, scoped key, rate limit, OpenAI-uyumlu uçlar, API Studio, Python/TS SDK | **Tested** |
| 6 | MacroAtlas Fast Response Engine: veri arayüzleri, analitik, güvenli SQL, kaynak takibi, grafikler | **Tested** |
| 6.1 | MacroAtlas gerçek uygulama entegrasyonu: assistant modülü, web sohbet ekranı + BFF, son kullanıcı izolasyonu, veri doğruluk denetimi, FX 500 düzeltmesi | **Tested** |
| 6.2 | Deterministik matematik motoru (sayfalama, TXT/CSV), MacroAtlas veri kurtarma, admission kuyruğu, kaynak verimliliği | **Tested** |
| 7 | Web araması + temel kaynaklı araştırma (L4), Tool Registry (7 araç), MCP istemcisi (sandbox, demo sunucu), finans önbellek tazeliği | **Tested** (7.1: sağlayıcı dayanıklılığı, Tool Registry/MCP ekranları). Security sayfası (oturum listesi, denetim kaydı) yapılmadı; API mevcut |
| 8 | Universal Agent Builder: agent CRUD/sürüm/kopya, 8 şablon, Agent Runtime (yetki → router → plan → araç → doğrulama), sınırlar, iptal, görev geçmişi, SDK 0.8.0, Agent Builder arayüzü | **Tested** |
| 8.1 | Prompt Registry (sürümleme, diff, geri dönüş, sıralı A/B, ajan sabitleme), finansal anlam doğrulayıcısı (a1-28 kök neden), yetki farkındalıklı arayüz (403'ler), ajan performansı (deterministik şerit, sysctlbyname), SDK 0.8.1 | **Tested** |
| 9 | Evrensel Bilgi Bankası + kaynaklı RAG: KB CRUD, 8 biçim, işleme hattı, sürümler, FTS5 + e5 embedding + hibrit RRF, dinamik Top-K, modelsiz yeniden sıralama, doğrulanmış atıflar, finansal belge zekâsı, router L5, sohbet kaynak kipleri/ekleri, Agent Builder KB, KB ekranı, SDK 0.9.0 | **Tested** |
| 9.1 | Çok dilli RAG (TR↔EN uyarlanabilir sorgu çevirisi), terminoloji motoru `fin-terms-2`, cevaplanabilirlik durumları, iddia düzeyinde doğrulama, çoklu belge karşılaştırması, retrieval olay döngüsü dışında, token gözlemlenebilirliği, SDK 0.9.1 | **Tested** — onaylandı |
| 10 | Gelişmiş Agentic RAG (L5): araştırma motoru (anlama → kural tabanlı plan → paralel görevler → kanıt → çelişki → Decimal hesap → doğrulanan anlatım), `/api/v1/research` + SSE + dışa aktarma, Araştırma Çalışma Alanı, ajan araştırma ayarları + 7 şablon, SDK 0.10.0, iki sınıflı eşzamanlılık | **Tested** (holdout v3 run 3: 0,733; üretime hazır değil) — kullanıcı onayı bekliyor; Phase 11'e geçilmedi |
| 11 | Deep Research | Planned |
| 12 | Multi-Agent Orchestration (+ isteğe bağlı A2A) | Planned |
| 13 | Live Voice (STT, VAD, TTS, barge-in) | Planned |
| 14 | Video Studio entegrasyonu | Planned |
| 15 | Memory System | Planned |
| 16 | Model Optimization, Playground, Comparison, Energy profiling | Planned |
| 17 | Evaluation + Production Monitoring + yük testleri | Planned |
| 18 | Dataset Manager | Planned |
| 19 | Fine-Tuning Studio (MLX LoRA) | Planned |
| 20 | Training Lab + Tokenizer Studio | Planned |
| 21 | Vision Studio | Planned |
| 22 | Workflow Builder | Planned |
| 23 | Agent Marketplace | Planned |
| 24 | Browser Extension | Planned |
| 25 | Cloud Providers (isteğe bağlı, bütçeli) | Planned |
| 26 | Production Deployment (Linux, Docker, HTTPS) | Planned |
| 27 | Desktop Packaging (Tauri/DMG) | Planned |
| 28 | Final Production Readiness + bağımsızlık kabul testi (+ Misafir modu, kayıt, onboarding, kotalar, ödeme — Phase 6.2 kararıyla buraya ertelendi) | Planned |

## Phase 2 sonrası notlar
- **Batching (Phase 16/17):** `mlx_lm.batch_generate` 4 dizide ~102 tok/s toplam verdi (sıralı ~40). Şu an eşzamanlı istekler sıraya giriyor (toplam ~42 tok/s). Sürekli batching, Phase 16'da kalite ve bellek testleriyle değerlendirilecek.
- **Ortak çıkarım servisi:** MacroAtlas (Phase 6) ve Video Studio (Phase 14) aynı motoru kullanmalı; kimlik doğrulama Phase 5'te.
- **Bilinen doğruluk zayıflıkları:** çok adımlı aritmetik ve finans hesapları (math-04, fin-02). Phase 3 router'ı bunları deterministik hesaplamaya yönlendirmeli.

## Phase 3 sonrası notlar
- **Router seviyeleri:**
  - Implemented: L0, L1, L3.
  - L2 için arayüz hazır, gerçek veri yok (Phase 6).
  - L4: Phase 16/25.
  - L5: Phase 9–10.
  - L6: Phase 11–12.
- **Router'ın sonraki fazlarla ilişkisi:**
  - Phase 4: AI Chat, `/api/v1/query` kullanmalı; devam (`continuation`) ve konuşma kimliği hazır.
  - Phase 5: tenant başlığı yerine kimlik doğrulanmış tenant gelmeli.
  - Phase 6: MacroAtlas veri kaynağı `DataSource` olarak kaydedilmeli; gerçek şema MacroAtlas kodundan okunmalı, uydurulmamalı.
- **Semantik önbellek:** Phase 9 embedding altyapısından sonra, doğrulanmış eşik ve yanlış isabet ölçümüyle.
- **Batching:** ADR-0012'ye göre ertelendi. B=4'te 111,8, B=8'de 202,4 tok/s toplam; istek başı 41'den 34 tok/s'ye düşüyor. Etkinleştirilirse yalnızca background, benchmark ve training sınıflarında, feature flag ile açılacak. Canlı ses asla batch'e alınmaz.
- **Performans:** Phase 2 benchmark'ındaki −%7 tok/s farkı prizde yeniden ölçülmeli. Zamanlayıcının payı A/B testiyle elendi.

## Phase 4 sonrası notlar
- **Phase 5:** `principal_resolver`, API anahtarı veya oturumdan gerçek principal üretmeli; depo ve motor kodu değişmeden kalır (ADR-0015). Sohbetlerdeki "başka sahip" senaryoları o zaman gerçek sunucuda da koşulmalı.
- **Çözümleyici iyileştirmeleri** (holdout hataları; ayrı ve yeni bir doğrulama setiyle, holdout'a göre değil):
  - yeni varlık tespiti ("Peki gümüş…")
  - "idi … oldu" kalıbı
  - "while" ile bağlanan çoklu varlık
  - devam sorusunda değer değişimi
- **Yapışkan bağlam penceresi** (Phase 15/16): bütçe aşıldığında blok halinde kaydırma, önek KV'yi korumak için. Phase 15'te özetleme ile birlikte değerlendirilecek.
- **Ölçüm:** gerçek tarayıcıda görünür TTFT ve render süresi; Playwright gibi bir araç Phase 17'de değerlendirilebilir (lisans ve bağımlılık onayıyla).
- **Entegrasyon:** MacroAtlas sohbet profili Phase 6'da, Video Studio karakter profili Phase 14'te bağlanacak (ADR-0017). `realtime` önceliği hazır.
- **Batching:** Phase 16; Phase 3 sonuçları geçerli (ADR-0012).

## Phase 5 sonrası notlar
- **Phase 6 (MacroAtlas):**
  - `macroatlas` profili hazır: model seçemez, deterministik öncelikli.
  - MacroAtlas backend'i bir **servis hesabı anahtarıyla**, sunucu tarafından bağlanmalı (örnek: `sdk/typescript/examples/macroatlas-backend.ts`). Tarayıcıya anahtar verilmez.
  - L2 `DataSource` gerçek MacroAtlas şemasından okunmalı.
- **Phase 7:** Security sayfası (aktif oturumlar, başarısız giriş ve anahtar olayları, denetim kaydı) araç izin motoruyla birlikte ele alınacak. Phase 5'te kimlik ve anahtar yönetimi API Studio'dadır. Bu taşıma kullanıcının onayına açık bir karardır.
- **Phase 14 (Video Studio):** `video_studio` profili hazır (realtime öncelik, ≤256 token, 30 sn zaman aşımı). Video Studio'nun kendi model süreci değiştirilmedi. Ortak servise geçiş kullanıcı onayıyla yapılacak.
- **Ölçeklenebilirlik:**
  - Tek süreçli sunucu, deterministik isteklerde ~1.000–1.400 istek/sn'de doyuyor. p95, c=16'da 60 ms'ye çıkıyor (hedef 20 ms; c≤8'de karşılanıyor).
  - Seçenekler (Phase 17'de ölçerek): çoklu worker (paylaşılan limiter gerekir), L0/L1 yolunun eşzamansız tam hızlı yürütülmesi, uvloop/httptools.
- **Çok sohbetli KV:** Tek KV slotu var. Eşzamanlı sohbetler sırayla çalışınca önek önbelleği her geçişte sıfırlanıyor (c≥2'de cached_tokens 0). Çok slotlu önek önbelleği Phase 16'da değerlendirilecek.
- **Holdout v2 hataları (38/40; kurallar holdout'a göre değiştirilmedi):**
  - hv2-04: "Şubat'ta Ocak'a göre yüzde kaç fazla" sorusu, ay adlarıyla eşleşen iki olgudan hesaplanmadı.
  - hv2-21: İngilizce "What if it had become …" varsayımsal kalıbı tanınmadı.
  - İkisi de yeni bir doğrulama setinde ele alınmalı.
- **Limiter:** Bellek içi ve tek süreçlik. Çok süreçli veya çok makineli dağıtımda paylaşılan depo gerekir (Phase 26).

## Phase 6 sonrası notlar
- **MacroAtlas'taki gerçek entegrasyon onay bekliyor.** Gerekli değişiklikler dosya dosya [MACROATLAS_INTEGRATION_GUIDE](docs/MACROATLAS_INTEGRATION_GUIDE.md) bölüm 6'da. MacroAtlas'ın mevcut `ai_analyst` modülü uygulanmamış bir durum özeti; dokunulmadı.
- **Veri tazeliği MacroAtlas'a bağlı:** veri alımı çalışmadığı için ECB kurları 2026-12-11'de kaldı ve döviz cevapları `stale` dönüyor. Veri alımını başlatmak MacroAtlas işletim kararıdır.
- **Planned kaynaklar:** TCMB EVDS ve kararları, BOJ kararları (yeniden dağıtım izni / `public_data=false`). Kripto, hisse ve endeks fiyatları lisans ya da veri yokluğu nedeniyle Unavailable. Yeni ücretli abonelik başlatılmadı.
- **Ölçek:** önbellekli uçtan uca p95 c=16'da 36 ms (hedef 20 ms; c≤8'de karşılanıyor). Motor süresi 1,1 ms. Tek süreç tavanı Phase 16/26'da ele alınacak (Phase 5 notuyla aynı).
- **Bilinen dil sınırları:** fh-35 ("2010-2020 arası" bitiş yorumu) ve fh-55 (İngilizce "If the dollar is 40 lira…" varsayımı) düzeltilmedi. Kural tabanlı ayrıştırıcı bilinmeyen ifadelerde güvenli tarafta kalır: veri çekmez veya netleştirme ister.

## Phase 6.2 sonrası notlar
- **Phase 28'e ertelenenler (kullanıcı kararı, 2026-12-22):** Misafir modu, kayıt ve onboarding, soru/kullanım kotaları, ödeme. Mevcut yönetici girişi, oturumlar, API anahtarları, yetkiler, rate limit, token ve donanım sınırları olduğu gibi korunuyor. Kişisel kullanım için yeni kota yok.
- **Token optimizasyonu** (bağlam sıkıştırma, dinamik bütçe) Phase 16'da. 6.2'de çıktı limitleri yükseltilmedi; otomatik devam yok.
- **Bellek:** 16 GB makinede Colima (6 GiB) + kullanıcı uygulamaları + Gemma birlikte çalışırken bellek baskısı sık sık seviye 2'ye çıkıyor ve model yüklemesi reddediliyor (bkz. RESOURCE_MANAGEMENT_GUIDE). Daha küçük yedek model ve Colima belleğinin küçültülmesi kullanıcı onayına bağlı.
- **Veri alımı Mac uykudayken çalışmaz.** Açılışta otomatik başlatma kurulmadı; kullanıcı kararı.
- **Matematik Planned:** sembolik cebir, denklem çözme, büyük sayı çarpanlara ayırma.
- **MacroAtlas'ta matematik sayfalama ve dışa aktarma Planned.** BFF izin listesine eklenmedi.

## Phase 7 hazırlığı — mevcut entegrasyon noktaları (bu aşamada hiçbir şey kurulmadı)
Phase 7'nin ilk önceliği kaynaklı internet araştırmasıdır: güncel olaylar, bilim, akademik makaleler, teknoloji, şirket haberleri, ekonomi, finans, resmî açıklamalar.

| Nokta | Bugünkü durum | Phase 7'de |
|---|---|---|
| Router `UNSUPPORTED` → `web_search` (`backend/router/intents.py`) | "Web araması yok" der; çalışıyormuş gibi yapmaz | Tool Registry'deki arama aracına yönlendirilecek (kullanıcı onayı / gizlilik politikası ile) |
| `send_message` ve komut çalıştırma | Reddediliyor | Onaylı araç çağrısı + izin motoru |
| `deep_research` niyeti (L6, `registry.py`) | `planned` | Phase 11 (Deep Research) arama aracını kullanacak |
| `DataSourceRegistry` / `DataSource` protokolü (`registry.py`) | L2 finans kaynakları (MacroAtlas) | Atıf veren arama sonuçları için benzer bir "kaynak" arayüzü (url, başlık, tarih, alıntı) |
| OpenAI uyumlu `/v1/chat/completions` | `tools`, `tool_choice`, `web_search_options` → 400 `unsupported_parameter` | Tool Registry hazır olunca kontrollü destek |
| Finans bağlayıcısı (`backend/finance/connectors/macroatlas.py`) | İzin listesi, loopback, boyut ve zaman sınırları, lisans bayrakları | MCP/araç bağlayıcıları için aynı güvenlik kalıbı (izin listesi, zaman aşımı, lisans/robots saygısı) |
| Kimlik / scope (`backend/auth/scopes.py`) | 11 scope + `users:delegate` | `tools:invoke` benzeri yeni scope, araç başına izin |
| SSE olayları | `route`, `queued`, `notice`, … | `tool_call` / `source` olayları eklenecek (izin listesiyle MacroAtlas'a da) |

İlkeler:
- Açık kaynak araçlar (ör. self-hosted metasearch, MCP sunucuları) Phase 7'de lisans ve gizlilik incelemesinden sonra seçilecek.
- Ücretli API kullanıcı onayı olmadan başlatılmaz.
- Kullanıcı verisi varsayılan olarak dışarı gönderilmez.

## Phase 7.1 sonrası notlar
- Sağlayıcı dayanıklılığı (devre kesici, fallback, GDELT) ve Tool Registry/MCP ekranları tamamlandı.
- Açık: Linux izolasyon uygulaması (bubblewrap/nsjail/container) — Linux dağıtımından önce zorunlu.
- Açık: ücretli genel arama adaptörünün uygulanması — kullanıcı onayı, sözleşme ve bütçe ile (şu an kapalı).
- Açık: Colima VM belleğini küçültme (MacroAtlas ile ortak; kullanıcı onayı gerekli).
- Açık: router'ın `code` niyeti verdiği olgusal sorular için araştırma kuralı (holdout v2 h2-30).
- Phase 8'e geçiş kullanıcı onayı bekliyor. → Onaylandı ve tamamlandı (aşağıya bakın).
- Colima 6 → 3 GiB kullanıcı onayıyla uygulandı (RESOURCE_MANAGEMENT_GUIDE §6c); "factual→code" sorunu Phase 8'de
  genel kuralla düzeltildi.

## Phase 8 sonrası notlar
- Tamamlandı: Agent Builder (API + UI + SDK), 8 şablon, runtime sınırları, görev geçmişi, holdout v1 (44),
  gerçek senaryolar (16), gerçek Chrome e2e, agent benchmark.
- ~~Açık: Prompt Registry~~ → Phase 8.1'de tamamlandı.
- L5 temel kaynaklı RAG Phase 9'da tamamlandı. Açık: gelişmiş agentic RAG (çok adımlı sorgu ayrıştırma, OCR, ölçek için ayrı vektör servisi — Phase 10) ve L6 (Deep Research / Multi-Agent, Phase 11–12) planlı; agent'larda
  çalışıyor gibi gösterilmez.
- Açık: Linux MCP izolasyonu (değişmedi), GDELT gerçek ortamda doğrulanmadı (değişmedi), SearXNG CAPTCHA/oran
  sınırları (aşılmaya çalışılmadı).
- Açık: MacroAI (MacroAtlas) tarafında agent entegrasyonu ve Video Studio entegrasyonu — AI Studio tarafı hazır
  (`/agents/templates/{id}/run`, SDK); bu projelerde kod değişikliği ayrı onay ister.
- Açık: tek model kopyası nedeniyle eşzamanlı model görevleri sıralı işlenir (kuyruk süresi raporlanır); sürekli
  batching Phase 16.

## Phase 8.1 sonrası notlar
- Tamamlandı:
  - Prompt Registry (API, arayüz, SDK) ve ajan sabitleme;
  - finansal anlam doğrulayıcısı ve bağımsız değerlendirici;
  - prompt holdout v1: ilk 64/81, düzeltme sonrası 79/81;
  - normal kullanıcıda 403'ler giderildi;
  - ajan performansı: L1 p50 9,4 → 2,5 ms; karma yükte L1 p95 8,9 sn → 7 ms.
- Açık:
  - çok yuvalı KV önbelleği (ajan L3 ilk çıktı 131 ms / doğrudan 61 ms; mimari değişiklik, Phase 16 adayı);
  - prompt paylaşımı ve ekip kütüphanesi (marketplace ile birlikte);
  - kaynak doğruluğunun otomatik ölçümü (Phase 17 değerlendirme altyapısı).
- Onaya açık:
  - `/api/openapi.json` ve `/api/docs` kimlik doğrulamasız (yalnızca 127.0.0.1);
  - yönetici hesabında biriken iptal edilmiş geçici anahtarların temizliği.
- Phase 9 (Knowledge Base + RAG) kullanıcı onayı bekliyor.

## Phase 9 sonrası notlar
- Tamamlandı: KB + RAG (API, UI, SDK), dondurulmuş holdout v1 (100), gerçek e5 embedding, performans ölçümü.
- Phase 10'a devredilenler (onaya açık):
  - model reddini güvenli biçimde ezebilen kanıt kontrollü cevap (holdout t-03);
  - "kısmi ret" cevaplarının sabit ret metnine normalize edilmesi (u-08);
  - OCR, PPTX/EPUB/XML; semantik önbellek (yanlış isabet ölçümüyle);
  - 100k+ parça için ANN dizini (STORAGE_AND_SCALABILITY_GUIDE);
  - başka bir kişinin yazdığı belgelerle bağımsız holdout v2.

## Phase 9.1 sonrası notlar
- Tamamlandı: çok dilli RAG, terminoloji, cevaplanabilirlik, iddia doğrulama, eşzamanlılık düzeltmesi
  (ADR-0041), holdout v2 (ilk 97/120), token raporu.
- Phase 10'a önerilenler (onaya açık):
  - diller arası R@5 ≥ 0,90 için onaylı küçük bir reranker değerlendirmesi (§21: indirme onaysız yapılmadı);
  - atıf doğruluğu (0,87) ve sayısal doğruluk: tablo hücresi ↔ dönem eşlemesi, basın bülteni çelişkisi (k-01),
    yeniden düzenlenmiş/orijinal rakam (k-04);
  - deterministik KB sorgularının GPU çıkarım eşzamanlılık sınırından ayrılması (ölçümle);
  - `/knowledge/search` için isteğe bağlı çeviri;
  - uzun finansal belgelerde Hit@1 (parçalama deneyi: 256'da 0,85);
  - enerji ölçümü (sudo gerektirmeyen bir yöntem bulunursa).

## Phase 10 sonrası notlar
- **Tamamlandı:** araştırma motoru (L5), `/api/v1/research`, Araştırma Çalışma Alanı, ajan araştırma ayarları ve 7 şablon, SDK 0.10.0, iki sınıflı eşzamanlılık (ADR-0043), `/knowledge/search` çeviri modu, deterministik KB sorgularının GPU yuvasından ayrılması.
- **Holdout v3:** run 1 0,573 → run 3 0,733. Run 2 geçersiz, kayıtları korundu.
- **Phase 11 veya sonrasına önerilenler (onaya açık):**
  - **Yeni holdout:** başkası tarafından yazılmış belgelerle kör bir holdout v4. Run 3 sonrası düzeltmeler (ölçek, varlık) holdout ile doğrulanmadı.
  - **Planlama:** çoklu işlem planlaması (çok adımlı sorular 0,267). Ayrıca düzyazıdaki çelişki değerlerinin kanıta dönüşmesi (çelişki kategorisi 0,4).
  - **Atıflar:** kullanılmayan atıfların azaltılması (run 3'te 43 adet).
  - **Önbellek:** MacroAtlas veri sürümünün araştırma önbellek anahtarına eklenmesi (şu an en fazla 10 dk gecikme).
  - **Ölçek:** kapasite için ikinci bir GPU düğümü veya sunucu (§22 nedeniyle bu phase'de yapılmadı; CAPACITY_AND_COST_REPORT).
  - **Diller arası arama:** `auto` modunun EN→TR kaçırması ("container handling capacity").

