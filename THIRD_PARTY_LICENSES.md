# Third-Party Licenses

AI Studio aşağıdaki açık kaynak paketleri **değiştirmeden, bağımlılık olarak** kullanır. Hiçbir üçüncü taraf kaynak kodu depoya kopyalanmamıştır.
Tam lisans metinleri ilgili paketin kurulu dizinindedir (`.venv/lib/python3.12/site-packages/*/LICENSE*`, `apps/frontend/node_modules/*/LICENSE*`).

## Python (runtime)
| Paket | Sürüm | Lisans |
|---|---|---|
| fastapi | 0.168.4 | MIT |
| starlette | 1.11.2 | BSD-3-Clause |
| pydantic / pydantic_core | 2.14.4 / 2.50.5 | MIT |
| uvicorn | 0.58.0 | BSD-3-Clause |
| SQLAlchemy | 2.1.10 | MIT |
| psutil | 7.2.2 | BSD-3-Clause |
| anyio | 4.16.0 | MIT |
| click | 8.5.1 | BSD-3-Clause |
| h11 | 0.16.0 | MIT |
| idna | 3.22 | BSD-3-Clause |
| opentelemetry-api | 1.46.2 | Apache-2.0 |
| typing_extensions | 4.16.0 | PSF-2.0 |
| typing-inspection, annotated-types, annotated-doc | — | MIT |

## Python (runtime — Phase 2 model motoru)
Lisanslar paket meta verisinden (`importlib.metadata`) okunmuştur.
| Paket | Sürüm | Lisans |
|---|---|---|
| mlx, mlx-metal | 0.33.0 | MIT |
| mlx-lm | 0.32.2 | MIT |
| transformers | 5.27.1 | Apache-2.0 |
| huggingface_hub | 2.8.0 | Apache-2.0 (çevrimdışı modda kullanılır) |
| hf-xet | 1.8.2 | Apache-2.0 |
| tokenizers | 0.23.3 | Apache-2.0 |
| safetensors | 0.8.0 | Apache-2.0 |
| sentencepiece | 0.2.3 | Apache-2.0 |
| kernels | 0.19.3 | Apache-2.0 |
| numpy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| Jinja2 / MarkupSafe | 3.1.6 / 3.0.4 | BSD-3-Clause |
| protobuf | 7.37.1 | BSD-3-Clause |
| PyYAML | 6.0.5 | MIT |
| regex | 2026.12.19 | Apache-2.0 AND CNRI-Python |
| tqdm | 4.70.2 | MPL-2.0 AND MIT (değiştirilmeden) |
| fsspec, click | — | BSD-3-Clause |
| filelock, tomlkit, truststore, rich, typer, markdown-it-py, mdurl | — | MIT |
| httpx2 / httpcore2 | 2.18.1 | BSD-3-Clause |
| shellingham | 1.5.4 | ISC |
| certifi | 2026.11.20 | MPL-2.0 (değiştirilmeden) |

## Python (yalnızca geliştirme)
pytest (MIT), httpx (BSD-3), httpcore (BSD-3), certifi (MPL-2.0), pluggy (MIT), iniconfig (MIT), packaging (Apache-2.0 OR BSD-2), Pygments (BSD-2), ruff (MIT).

## JavaScript (arayüz paketine giren)
| Paket | Sürüm | Lisans |
|---|---|---|
| react, react-dom | 19.3.1 | MIT |
| zustand | 5.1.0 | MIT |
| lucide-react | 1.94.0 | ISC |
| tailwindcss (derlenmiş CSS) | 4.3.5 | MIT |
| katex (Phase 4; matematik gösterimi, tembel yüklenen parça + fontlar) | 0.19.1 | MIT |
| commander (katex'in tek geçişli bağımlılığı; tarayıcı paketine girmez, yalnızca katex CLI) | 15.1.0 | MIT |

## JavaScript (yalnızca geliştirme/derleme)
vite, @vitejs/plugin-react, @tailwindcss/vite, vitest, jsdom, @testing-library/*, eslint, typescript-eslint, eslint-plugin-react-hooks, globals, @types/* (MIT); typescript (Apache-2.0).
Geçişli bağımlılıklarda ayrıca: ISC, BSD-2/3, BlueOak-1.0.0, MIT-0, 0BSD, CC0-1.0, MPL-2.0 (değiştirilmeden), CC-BY-4.0 (caniuse-lite verisi — © caniuse.com, atıf).

## Modeller
| Model | Kaynak | Lisans | Kullanım |
|---|---|---|---|
| Gemma 4 E4B-it, MLX 4-bit (`mlx-community/gemma-4-e4b-it-4bit`, rev 475b908, metin-only) | Video Studio klasörü, salt okunur yol referansı | Apache-2.0 (README + klasördeki LICENSE) | Yerel çıkarım; AI Studio ağırlıkları kopyalamaz veya dağıtmaz |
| multilingual-e5-small (`intfloat/multilingual-e5-small`, rev 614241f, ~466 MB) — Phase 9 | Kullanıcı onayıyla indirildi → `storage/models/embeddings/` (git dışı) | MIT (model kartı) | Yerel embedding (MLX, 384 boyut); ağırlıklar depoya girmez, dağıtılmaz |

Whisper large-v3-turbo (Video Studio'da) Phase 2'de kullanılmadı (Phase 13).

## Referans alınan ama kodu kullanılmayan projeler
Bkz. docs/OPEN_SOURCE_RESEARCH.md. Ticari olmayan veya kaynak-açık kısıtlı lisanslı projelerden (RAG_Techniques, agents-towards-production, n8n, Phoenix, Open WebUI) kod alınmamıştır (ADR-0005).

Phase 3: yeni üçüncü taraf bağımlılık eklenmedi. Router, hesap ve önbellek kodu projeye özgüdür; standart kütüphane kullanır.

Phase 4: tek yeni bağımlılık `katex` 0.19.1 (MIT; geçişli: `commander` 15.1.0, MIT). Proje içine `--save-exact` ile kuruldu; sistem geneli kurulum yok. Markdown ayrıştırıcısı ve kod vurgulayıcı projeye özgüdür (ADR-0018). Python tarafında yeni bağımlılık yok.

Phase 5: **çalışma zamanına yeni bağımlılık eklenmedi.**
- Kimlik doğrulama yalnızca Python standart kütüphanesini kullanır: `hmac`/`hashlib` (HMAC-SHA256, scrypt), `secrets`. Kendi kriptografik algoritmamız yok (ADR-0019).
- Python SDK'nın tek çalışma zamanı bağımlılığı, sunucuda zaten bulunan `httpx`'tir (BSD-3-Clause).
- TypeScript SDK'nın çalışma zamanı bağımlılığı yoktur; derlemede frontend'in TypeScript derleyicisi kullanılır (Apache-2.0).
- SDK'lar PyPI'ye veya npm'e yayınlanmadı.

Yalnızca uyumluluk testleri için (dağıtılmaz, uygulama paketine girmez):

| Paket | Sürüm | Lisans | Nerede |
|---|---|---|---|
| openai (Python, resmî istemci) | 3.74.1 | Apache-2.0 | `.venv` (geliştirme) |
| jiter (openai bağımlılığı) | 0.21.0 | MIT | `.venv` (geliştirme) |
| sniffio (openai bağımlılığı) | 1.3.1 | MIT OR Apache-2.0 | `.venv` (geliştirme) |
| httpx2 / httpcore2, anyio, pydantic, typing-extensions | (yukarıda) | BSD-3 / MIT / PSF | zaten kurulu |
| openai (npm, resmî JS istemcisi) | 7.80.0 | Apache-2.0 (çalışma zamanı bağımlılığı yok) | `tests/compat/node_modules` (Git dışı) |

Tarayıcı doğrulaması sistemde zaten kurulu Google Chrome'u headless modda (CDP) kullanır. Yeni tarayıcı veya otomasyon paketi (Playwright, Puppeteer, Selenium) indirilmedi.

Phase 6: **yeni yazılım bağımlılığı eklenmedi** (bağlayıcı mevcut `httpx` paketini kullanır; grafikler saf SVG).
- **Veri lisansları:** AI Studio finansal veri dağıtmaz ve saklamaz. Veriler MacroAtlas'tan istek anında okunur ve kaynak atfıyla gösterilir.
- Kaynak lisans kodları ve bayrakları (CC-BY-4.0, ECB-STATISTICS, BIS-STATISTICS, US-EIA-PUBLIC-DOMAIN, EUROSTAT-REUSE, FED/FRED/BEA kamu malı, BOE-DATABASE-OGL…) MacroAtlas kayıtlarından gelir: docs/FINANCIAL_DATA_SOURCES.md.
- Hiçbir kaynak `allows_api_redistribution` vermez. CSV/PNG dışa aktarma kaynak bayraklarına bağlıdır.

## Phase 7 — web araması, Tool Registry, MCP
Lisanslar kurulu paket meta verisinden (`importlib.metadata`, License-Expression) okunmuştur. Hepsi değiştirilmeden bağımlılık olarak kullanılır.

| Paket | Sürüm | Lisans | Neden |
|---|---|---|---|
| trafilatura | 2.4.0 | Apache-2.0 | Web sayfasından ana metin çıkarma |
| courlan | 1.5.0 | Apache-2.0 | trafilatura (URL normalizasyonu) |
| htmldate | 1.11.0 | Apache-2.0 | trafilatura (yayın tarihi) |
| lxml | 6.2.1 | BSD-3-Clause | trafilatura (HTML ayrıştırma) |
| dateparser | 1.5.1 | BSD-3-Clause | htmldate |
| python-dateutil | 4.0.0 | BSD-3-Clause | dateparser/htmldate |
| pytz / tzdata / tzlocal | 2026.6 / 2026.6 / 5.4.5 | MIT / Apache-2.0 / MIT | dateparser |
| charset-normalizer | 3.5.3 | MIT | trafilatura |
| urllib3 | 2.8.1 | MIT | trafilatura (AI Studio ağ isteklerinde kullanılmaz; okuyucu httpx + kendi SSRF katmanı) |
| mcp / mcp-types | 2.4.0 / 2.4.0 | MIT | Resmî Model Context Protocol Python SDK'sı |
| jsonschema / jsonschema-specifications / referencing / rpds-py | 4.26.0 / 2025.9.1 / 0.37.0 / 2026.9.1 | MIT | Araç girdi/çıktı şeması doğrulama (mcp de kullanır) |
| attrs | 26.1.0 | MIT | jsonschema |
| sse-starlette | 4.0.1 | BSD-3-Clause | mcp |
| python-multipart | 0.0.37 | Apache-2.0 | mcp |
| PyJWT | 2.15.1 | MIT | mcp (AI Studio'da kullanılmaz) |
| cryptography / cffi / pycparser | 51.0.1 / 2.1.1 / 3.12 | Apache-2.0 OR BSD-3-Clause / MIT-0 / BSD-3-Clause | PyJWT/mcp |

### Ayrı servis (kod AI Studio'ya dahil değil)
| Bileşen | Sürüm | Lisans | Kullanım |
|---|---|---|---|
| SearXNG (resmî Docker imajı `searxng/searxng@sha256:56b2e6d3…`) | 2026.12.22+3d7dbb6a3 | AGPL-3.0-or-later | Değiştirilmeden, ayrı bir container olarak yalnızca 127.0.0.1:8888'de çalışır. AI Studio onunla yalnızca HTTP/JSON üzerinden konuşur; SearXNG kodu kopyalanmaz, bağlanmaz veya dağıtılmaz. Ağa açılmadığı için AGPL'nin ağ kullanıcılarına kaynak sunma yükümlülüğü doğmaz; uygulama internete açılırsa bu yeniden değerlendirilmelidir. |

### Veri hizmetleri (Phase 7.1)
| Hizmet | Koşul | Kullanım |
|---|---|---|
| GDELT Project DOC 2.0 API | GDELT veri setleri akademik, ticari ve kamusal her türlü kullanım için ücretsiz ve sınırsızdır; **kullanım veya yeniden dağıtımda GDELT Project'e atıf ve https://www.gdeltproject.org/ bağlantısı zorunludur** (gdeltproject.org/about.html, 2026-12-22 okundu). API: 5 saniyede en fazla 1 istek. | Yalnızca SearXNG haber araması arızalandığında yedek; atıf kaynak panelinde ("GDELT Project üzerinden") ve bu dosyada. Anahtar yok, ücret yok. |

SearXNG container'ına salt okunur bağlanan `configs/searxng/sitecustomize.py` AI Studio'nun kendi dosyasıdır (MIT,
proje lisansı); SearXNG kaynak kodu değiştirilmez. Yalnızca curl_cffi oturum seçeneğinde ECH'yi kapatır
(Phase 7.1 ağ uyumluluğu; bkz. WEB_SEARCH_GUIDE §6).

Değerlendirilip **kurulmayanlar**: Crawl4AI (Playwright/Chromium gerektirir, büyük; trafilatura yeterli), ücretli arama API'leri (Brave/Bing/Google/Tavily vb. — ücret/anahtar gerektirir). Ayrıntılar docs/WEB_SEARCH_GUIDE.md.

## Phase 8 — Agent Builder
**Yeni yazılım bağımlılığı eklenmedi** (Python, npm ve SDK'lar dahil). Agent runtime mevcut FastAPI, SQLAlchemy,
Pydantic, httpx ve Tool Registry'yi kullanır; arayüz mevcut React/Tailwind/lucide paketlerini kullanır.
`psutil` (BSD-3-Clause) zaten `requirements.txt` içindeydi; benchmark betiği onu yeniden kullanır.

- **Gerçek tarayıcı testi** (`scripts/e2e_agents_ui.py`): kurulu Google Chrome + MacroAtlas deposundaki mevcut
  Playwright paketi (Apache-2.0) `NODE_PATH` ile **salt okunur** kullanılır (Phase 7'deki yöntem). AI Studio'ya
  Playwright eklenmedi, tarayıcı indirilmedi; MacroAtlas dosyaları değiştirilmedi.
- **Şirket finansalları**: ABD SEC EDGAR XBRL verileri (kamu bilgisi; `SEC-PUBLIC-INFORMATION`) MacroAtlas
  üzerinden istek anında okunur. Her cevapta SEC kaynağı, form türü, dönem ve dosyalama tarihi gösterilir; AI Studio
  bu veriyi saklamaz ve dağıtmaz (yalnızca 1 saatlik bellek içi önbellek).
- Şablonlar, platform kuralları ve politika metinleri AI Studio'nun kendi içeriğidir (proje lisansı).

## Phase 9 — Bilgi Bankası ve RAG
| Paket / varlık | Sürüm | Lisans | Kullanım |
|---|---|---|---|
| pypdf | 7.4.2 | BSD-3-Clause | PDF metin çıkarımı (saf Python; makro/JS çalıştırmaz). `.venv` içine kuruldu, `requirements.txt`'e sabitlendi |
| multilingual-e5-small | rev 614241f | MIT | Yukarıdaki "Modeller" tablosu; isteğe bağlı (yoksa yalnız BM25) |
| SQLite FTS5 | sistem SQLite | Public domain | Sözcüksel (BM25) dizin; yeni paket değil |

Vektör deposu için FAISS / sqlite-vec / Qdrant **eklenmedi**: NumPy ile tam (exact) kosinüs araması ölçülen
boyutlarda hedefleri karşıladı (ADR-0032, STORAGE_AND_SCALABILITY_GUIDE). OCR motoru eklenmedi; taranmış PDF
`ocr_required` durumuyla işaretlenir. Kurgusal test belgeleri (`backend/benchmarks/rag_corpus_v1.py`, `rag_dev_v1.py`)
AI Studio'nun kendi içeriğidir; gerçek kurum adı ve rakamı içermez.

## Phase 9.1 — Çok dilli RAG

Yeni paket, model ya da veri seti **eklenmedi**.
- Sorgu çevirisi mevcut Gemma 4 E4B ile yapılır.
- Embedding mevcut multilingual-e5-small ile yapılır.
- Token sayımı mevcut `tokenizers` paketiyle ve yerel tokenizer dosyasıyla yapılır.
- Terminoloji sözlüğü bu proje için elle yazıldı; harici bir sözlükten kopyalanmadı.
- Reranker indirilmedi.

## Phase 10

- Yeni üçüncü taraf paket yok.
- Araştırma motoru, MacroAtlas'ın sağladığı veri kaynaklarını kullanır: SEC EDGAR XBRL (kamu malı), World Bank / IMF / OECD / BIS, merkez bankaları. Her kaynağın lisansı atıf ve dışa aktarma meta verisinde (`license`) korunur.
- Kurgusal test belgeleri bu proje için yazıldı.
