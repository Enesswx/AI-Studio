# AI Studio

Local-first, enerji verimli, modüler yapay zekâ platformu. Hedef: doğru cevabı **mümkün olan en düşük işlem, enerji ve gecikmeyle** üretmek — LLM'i yalnızca gerçekten gerektiğinde çalıştırmak.

> Durum: **Phase 10 (Gelişmiş Agentic RAG, L5) tamamlandı — sürüm 0.10.0.** Onay bekleniyor; Phase 11'e geçilmedi. **Üretime hazır değildir.** Bağımsız holdout v3 run 3 sonuçları: geçme 0,733, yanlış cevap 0,157 ([docs/RESEARCH_EVALUATION_REPORT.md](docs/RESEARCH_EVALUATION_REPORT.md)).
> **Phase 10:** Çok adımlı, kaynaklı araştırma yapılabilir: şirket analizi (SEC XBRL, MacroAtlas üzerinden), çok şirketli karşılaştırma, makro/merkez bankası verisi, belge hesapları ve çelişki tespiti. Rakamlar yalnızca kanıttan ve deterministik hesaplardan gelir; model yalnızca doğrulanan kısa bir açıklama yazar. `/api/v1/research`, Araştırma Çalışma Alanı ekranı, ajan araştırma ayarları ve 7 araştırma şablonu eklendi; SDK sürümü 0.10.0. Başlangıç noktası: [docs/ADVANCED_AGENTIC_RAG_GUIDE.md](docs/ADVANCED_AGENTIC_RAG_GUIDE.md). Kapasite: [docs/CAPACITY_AND_COST_REPORT.md](docs/CAPACITY_AND_COST_REPORT.md).
> **Phase 9.1:** TR↔EN diller arası soru-cevap. Sorgu yalnızca gerektiğinde, yerel Gemma ile çevrilir; harici çeviri yoktur. Sürümlü finansal terminoloji sözlüğü eklendi. Her cevap bir cevaplanabilirlik durumu ve gerekçe kodu taşır (güven yüzdesi gösterilmez). İddiaları cümle düzeyinde doğrulanır ve gerçek tokenizer ile ölçülen token kullanımı raporlanır. Kılavuzlar: [docs/MULTILINGUAL_RAG_GUIDE.md](docs/MULTILINGUAL_RAG_GUIDE.md), [docs/QUERY_TRANSLATION_GUIDE.md](docs/QUERY_TRANSLATION_GUIDE.md), [docs/FINANCIAL_TERMINOLOGY_GUIDE.md](docs/FINANCIAL_TERMINOLOGY_GUIDE.md), [docs/ANSWER_RELIABILITY_GUIDE.md](docs/ANSWER_RELIABILITY_GUIDE.md), [docs/TOKEN_USAGE_REPORT.md](docs/TOKEN_USAGE_REPORT.md).
> **Bilgi Bankası:** belge yükleme (PDF, DOCX, XLSX, CSV, JSON, HTML, MD, TXT), sürümleme, hibrit arama (BM25 + yerel e5 embedding) ve **sunucu doğrulamalı atıflı** cevaplar. Belgede olmayan bilgi için sabit ret: "Seçilen belgelerde bu soruyu doğrulayacak yeterli bilgi bulamadım." Sohbette kaynak seçici ve ekler; ajanlara KB bağlama. Kılavuzlar: [docs/KNOWLEDGE_BASE_GUIDE.md](docs/KNOWLEDGE_BASE_GUIDE.md), [docs/RAG_ENGINE_GUIDE.md](docs/RAG_ENGINE_GUIDE.md), [docs/CITATION_GUIDE.md](docs/CITATION_GUIDE.md). Ölçüm: [docs/RAG_EVALUATION_REPORT.md](docs/RAG_EVALUATION_REPORT.md).
> **Prompt Registry:** prompt'ları değişkenlerle kaydetme, sürümleme (diff, geri dönüş), sıralı A/B karşılaştırma ve ajanlara sabit sürümle bağlama. Kılavuzlar: [docs/PROMPT_REGISTRY_GUIDE.md](docs/PROMPT_REGISTRY_GUIDE.md), [docs/PROMPT_VERSIONING_GUIDE.md](docs/PROMPT_VERSIONING_GUIDE.md). Şirket finansallarında kavram/ölçek/dönem doğrulaması: [docs/FINANCIAL_VALIDATION_GUIDE.md](docs/FINANCIAL_VALIDATION_GUIDE.md).
> **Agents ekranı:** şablondan ya da sıfırdan ajan oluşturma; araç izinleri, veri kaynakları, token/adım/süre sınırları; test koşusu (canlı akış, iptal); görev geçmişi. Ajanlar aynı router'ı kullanır: hesap ve finans soruları modelsiz cevaplanır, model yalnızca gerektiğinde çağrılır. Kılavuzlar: [docs/AGENT_BUILDER_GUIDE.md](docs/AGENT_BUILDER_GUIDE.md), [docs/AGENT_RUNTIME_GUIDE.md](docs/AGENT_RUNTIME_GUIDE.md).
> MacroAtlas yığını: `.venv/bin/python scripts/macroatlas_stack.py start|status|stop`.
> Yerel arama servisi (isteğe bağlı): `.venv/bin/python scripts/searxng_service.py start|status|stop`. Kılavuz: docs/WEB_SEARCH_GUIDE.md.
>
> **Çalışma zamanı gereksinimleri (Phase 7):**
> - Python bağımlılıkları `requirements.txt` içinde (trafilatura, mcp).
> - Genel web/haber araması için Colima/Docker'da tek bir SearXNG container'ı (yaklaşık 100 MB RAM). Yoksa Wikipedia, arXiv, Crossref ve SEC doğrudan çalışır.
> - MCP için macOS `sandbox-exec`.
> - Ücretli API, anahtar veya Claude/Anthropic bağımlılığı yoktur. SEC XBRL değerleri için isteğe bağlı `AISTUDIO_SEC_USER_AGENT`.
> - Tüm istekler kimlik doğrulamalı Gateway'den geçer: API anahtarı veya arayüz oturumu → scope → hız limiti → Query Router → model.
> - **Finans soruları** (politika faizi, döviz, emtia, enflasyon, getiri, DCA…) MacroAtlas'ın gerçek verisiyle, **model çağrılmadan** ve kaynak + gözlem tarihiyle cevaplanır. Veri yoksa sayı üretilmez; bayat veri "güncel" diye sunulmaz. Arayüzde **Financial Assistant** ekranı var.
> - OpenAI uyumlu `/v1/chat/completions` uç noktası var. Python ve TypeScript SDK'ları bulunuyor. **API Studio** ekranında anahtarlar, profiller, istek test aracı ve kullanım bilgisi yer alıyor.
> - Sohbet ekranındaki her mesaj Query Router'dan geçer. Hesap ve finans veri soruları modele gitmeden cevaplanır; diğerleri yerel Gemma 4 E4B ile akış halinde cevaplanır.
>
> Ayrıntılar: [PROJECT_STATUS.md](PROJECT_STATUS.md), [ROADMAP.md](ROADMAP.md).

## AI Studio'yu açma ve giriş
1. **`AI Studio.command`** dosyasına çift tıklayın. Backend ve arayüz başlar (backend kodu güncellendiyse eski süreç kendiliğinden yeniden başlatılır). Tarayıcıda **tek kullanımlık giriş bağlantısı** açılır ve yönetici olarak otomatik giriş yapılır. Bağlantı 10 dakika geçerlidir ve tek kullanımlıktır.
2. Oturum 12 saat sürer. Süre dolunca veya başka sekmede çıkış yapılınca giriş ekranı açılır ve "Oturumunuz sona erdi" yazar.
3. Yeniden giriş:
   - `AI Studio.command`'ı tekrar çalıştırın, ya da
   - terminalde `.venv/bin/python -m backend.auth.cli login-link --open` komutunu çalıştırın, ya da
   - **Ayarlar → Hesap** bölümünden parola belirlediyseniz giriş ekranında kullanıcı adı (`admin`) ve parolayla girin.
4. Ekranın üstünde **"Arayüzün yeni bir sürümü var"** bandı görünürse **Yenile**'ye basın: o sekme eski bir paketi çalıştırıyordur.
5. **"Backend'e ulaşılamıyor (bağlantı hatası)"** yalnızca backend gerçekten kapalıyken görünür. `AI Studio.command` ile başlatın; ekran bağlantı gelince kendiliğinden düzelir ve oturum korunur. Oturum sorunları bu mesajla değil, giriş ekranıyla gösterilir.

## API anahtarları
- Program erişimi için: **API Studio → Anahtarlar → Yeni anahtar**. Değer yalnızca bir kez gösterilir. Arayüz anahtar saklamaz; tarayıcı oturumu HttpOnly çerezle çalışır.
  ```bash
  curl -s http://127.0.0.1:8760/api/v1/query -H "Authorization: Bearer $AISTUDIO_API_KEY" \
       -H 'content-type: application/json' -d '{"query": "17 * 23 kaç?"}'
  ```
- Rehberler: [Kimlik doğrulama](docs/AUTHENTICATION_GUIDE.md) · [SDK](docs/SDK_GUIDE.md)

## Sohbet kısayolları
| Kısayol | İşlev |
|---|---|
| Ctrl/⌘ + Shift + O | Yeni sohbet |
| Ctrl/⌘ + K | Sohbetlerde ara |
| Ctrl/⌘ + Shift + I | Cevap metadata'sını göster/gizle |
| Esc | Üretimi durdur |
| / | Mesaj kutusuna odaklan |
| Enter | Gönder |
| Shift + Enter | Yeni satır |

## Başlatma / durdurma
- Çift tıklayın: **`AI Studio.command`** → backend (127.0.0.1:8760) + arayüz (127.0.0.1:5760) başlar, sağlık kontrolü yapılır, tarayıcı açılır.
- Durdurmak için: **`Stop AI Studio.command`** (yalnızca AI Studio'nun kendi süreçlerini kapatır).
- API dokümanı: http://127.0.0.1:8760/api/docs
- Loglar: `storage/logs/` · Veritabanı: `storage/db/ai_studio.db`

İlk çalıştırmada eksikse `.venv` ve `node_modules` otomatik kurulur (yalnızca bu klasöre).

## Geliştirme
```bash
python3.12 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
.venv/bin/python -m pytest && .venv/bin/ruff check .
cd apps/frontend && npm ci && npm run typecheck && npm run lint && npm test && npm run build
npm run dev   # geliştirme sunucusu (5760, /api → 8760 proxy)
.venv/bin/python scripts/chat_benchmark.py          # gerçek model sohbet benchmark'ı (AI Studio açıkken)
AISTUDIO_REAL_MODEL_TESTS=1 .venv/bin/python -m pytest tests/real_model   # sandbox-exec ile ağ engelli bağımsızlık testi dahil
# Test/benchmark betikleri kendi geçici tmp-* hesaplarını açar ve çıkışta iptal eder (scripts/temp_accounts.py)
.venv/bin/python scripts/temp_accounts.py --sweep # çöken koşulardan kalan tmp-* kayıtlarını iptal et
node scripts/e2e_phase5_1.mjs                    # gerçek Chrome E2E (gerçek oturum, baypas yok; AI Studio açıkken)
.venv/bin/python scripts/security_check.py --save # gerçek sunucu güvenlik kontrolü (yalnızca 127.0.0.1)
.venv/bin/python scripts/api_benchmark.py        # API benchmark (1/2/4/8/16 eşzamanlılık, bellek korumalı)
.venv/bin/python scripts/sdk_compat.py --save    # resmî OpenAI istemcileri + SDK'lar, gerçek Gemma
.venv/bin/python scripts/macroatlas_readonly_api.py start  # MacroAtlas API'si, salt okunur DB rolüyle (finans verisi için)
.venv/bin/python scripts/finance_eval.py         # finans dev seti (192), gerçek MacroAtlas verisi
.venv/bin/python scripts/finance_api_check.py    # finans uçtan uca HTTP + SDK (--explain: gerçek Gemma)
.venv/bin/python scripts/finance_benchmark.py    # finans benchmark (7 profil × 1/2/4/8/16, bellek korumalı)
```

## Bağımsızlık
Çalışma zamanında Claude, Anthropic API, Claude Code veya ücretli bir bulut servisi kullanılmaz. Varsayılan olarak yalnızca `127.0.0.1` dinlenir. Kimlik doğrulama tamamen yereldir. Phase 5'te tam API yığını (kimlik doğrulama, iki SDK, OpenAI istemcisi, Gemma) işletim sistemi düzeyinde ağ engeli altında doğrulandı. Bkz. [ADR-0001](docs/adr/0001-local-first-independence.md).

## Belgeler
[Sistem raporu](docs/SYSTEM_REPORT.md) · [Mimari](docs/ARCHITECTURE.md) · [Bağımlılıklar](docs/DEPENDENCY_ANALYSIS.md) · [Açık kaynak araştırması](docs/OPEN_SOURCE_RESEARCH.md) · [API](docs/API_REFERENCE.md) · [Kimlik doğrulama](docs/AUTHENTICATION_GUIDE.md) · [SDK](docs/SDK_GUIDE.md) · [Agent Builder](docs/AGENT_BUILDER_GUIDE.md) · [Agent runtime](docs/AGENT_RUNTIME_GUIDE.md) · [Prompt Registry](docs/PROMPT_REGISTRY_GUIDE.md) · [Prompt sürümleme](docs/PROMPT_VERSIONING_GUIDE.md) · [Bilgi bankası](docs/KNOWLEDGE_BASE_GUIDE.md) · [Belge işleme](docs/DOCUMENT_PROCESSING_GUIDE.md) · [RAG motoru](docs/RAG_ENGINE_GUIDE.md) · [Getirme](docs/RETRIEVAL_GUIDE.md) · [Embedding](docs/EMBEDDING_GUIDE.md) · [Vektör depolama](docs/VECTOR_STORAGE_GUIDE.md) · [Atıf](docs/CITATION_GUIDE.md) · [Finansal belgeler](docs/FINANCIAL_DOCUMENT_GUIDE.md) · [RAG değerlendirmesi](docs/RAG_EVALUATION_REPORT.md) · [Depolama ve ölçek](docs/STORAGE_AND_SCALABILITY_GUIDE.md) · [Finansal doğrulama](docs/FINANCIAL_VALIDATION_GUIDE.md) · [Kaynak yönetimi](docs/RESOURCE_MANAGEMENT_GUIDE.md) · [Modeller](docs/MODEL_GUIDE.md) · [MacroAtlas entegrasyonu](docs/MACROATLAS_INTEGRATION_GUIDE.md) · [Finansal veri kaynakları](docs/FINANCIAL_DATA_SOURCES.md) · [Güvenlik](docs/SECURITY.md) · [Testler](docs/TEST_REPORT.md) · [Performans](docs/PERFORMANCE_REPORT.md) · [Lisanslar](THIRD_PARTY_LICENSES.md)
