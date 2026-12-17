# CLAUDE.md — l10n_tr_sovos_efatura (Odoo 18 × Sovos e-Fatura / e-Arşiv)

Odoo 18 Community modülü: Sovos (GİB özel entegratörü) üzerinden e-Fatura ve e-Arşiv gönderimi, gelen alış faturalarını alma, durum takibi, TİCARİFATURA kabul/red, iptal/yeniden gönderim, kur farkı faturası, PDF arşivi, VKN cache, çok şirket. Gönderim öncesi UBL-TR XSD + iş kuralı doğrulaması ve **atomik fatura numarası** rezervasyonu.

- GitHub: https://github.com/SHapeloglu/l10n_tr_sovos_efatura — repo sürümü **18.0.8.0.8** (2026-11-28; `find_mapping` joker/Türkçe harf düzeltmesi — odoo18-test DB ve imaj 18.0.8.0.8 (2026-11-30); prod hâlâ eski imajda; 18.0.8.0.7 = gelen fatura cron + eşleme sihirbazı + pasif döviz, 2026-10-07)
- Mimari: `architect.md` · Görevler: `task.md` · Fikirler: `backlog.md` · Günlük: `session.md`

## 📍 Kaldığımız yer (2026-12-17)

- **Modül:** repo ve `odoo18-test` imajı 18.0.8.0.8 (2026-11-30 dağıtıldı); `odoo18-test` DB'de `installed|18.0.8.0.8`. Prod imajı ve DB eski (`odoo18:pre-18.0.8.0.8` geri dönüş etiketi). Repo testleri temiz DB'de 302 test, 0 hata (2026-11-09); 18.0.8.0.8 ile 303 test, 0 hata (2026-11-28, geçici DB). `main` ve PR #6, #7, #8 birleşik.
- **⚠ Prod DB'de modül kurulu değil:** `olap_prod` → `ir_module_module` `uninstalled` (2026-11-08, 2026-11-10 ve 2026-12-17'de doğrulandı). Prod'a kurulum (`-i`) yalnızca kullanıcı onayıyla ve SOAP doğrulamasından sonra.
- **Gerçek Sovos testi yapılmadı.** SOAP katmanı resmi örnek şemayla uyuşmuyor (ad alanı ve operasyon adları); Sovos test hesabı olmadan doğrulanamaz.
- **Sunucu sıkılaştırma yapıldı:** conf'larda `db_name`/`dbfilter`/`list_db=False`, `http_interface=127.0.0.1`, `proxy_mode=True`, yeni `admin_passwd`; PostgreSQL 5432 4 IP'ye daraltıldı, pg_hba `hostssl`.
- **Bekleyen (kullanıcıda, 2026-12-13):** Süresi dolmuş sertifika yok; `certbot.timer` otomatik yeniliyor. Kalan: `erpopenpy`/`nexmeet.powerbiegitimi.com` için A kaydı (webdehasi paneli) ve `powerbiegitimi.com`, `izmirbarkod.net.tr` alan adlarının 178.210.171.99'dan 95.111.242.96'ya yönlendirilmesi. Ayrıntı `task.md`'de. Kayıtlar `dig` ile görünmeden elle `certbot renew` çalıştırma (LE: saatte 5 başarısız deneme).
- **Güvenlik durumu (2026-11-10):** UFW varsayılanı deny; 1433, 8090, 8085 için kural yok. Ollama 11434 dışarıya dinlemiyor. VNC 5901 tüm arayüzlerde dinliyor, dışarıdan UFW ile kapalı; durdurulup durdurulmayacağı kullanıcı kararı. Root `claude` süreçleri (PID 1565460, 2223229, 3927474) kullanıcıya ait, dokunulmaz. Disk %88.
- **Sonraki modül işi:** ⚠ SOAP katmanını Sovos test hesabıyla doğrula (örnek istemci şemasıyla uyuşmuyor — task.md).
- Sunucuya `ssh contabo` takma adıyla erişilebiliyor. Salt okunur kontroller bu yoldan yapılır; restart, servis durdurma ya da yapılandırma değişikliği için kullanıcı onayı al. Uzun komutları `cat > script.sh <<'EOF'` + `bash script.sh` biçiminde ver — doğrudan yapıştırmada satırlar karışıyor.
- Test çalıştırma (2026-11-28, sunucuda doğrulandı; `/tmp/sovos_pr` ve `run_tests.sh` artık yok): modül kodu imajdan (`odoo18:latest`, `/opt/odoo/custom_addons/l10n_tr_sovos_efatura`) geçici dizine kopyalanır, üzerine repo dosyaları yazılır (`services/schemas/` imajdan gelir). Sonra `docker run --rm --network ortak-db -u odoo` ile `--addons-path=/tmp/extra,...`, `-d sovos_ci_test --db-filter '^sovos_ci_test$'`, `-i l10n_tr_sovos_efatura --test-enable --test-tags=/l10n_tr_sovos_efatura --stop-after-init --no-http`. DB önce `postgres-ortak` içinde `CREATE DATABASE sovos_ci_test OWNER uygulama` ile açılır, test sonunda silinir. Başarı: `odoo.tests.stats` satırı; `FAIL:` satırı olmamalı. Konteyner durdururken `docker ps --filter ancestor=odoo18:latest` KULLANMA — prod da bu imajı kullanır; ad ile hedefle.

## ⚠️ Sunucu düzeni (2026-11-08 incelemesi — Docker)

- Odoo **Docker** konteynerlerinde çalışıyor (systemd `odoo18-*` servisleri pasif, `/etc/odoo` yok). Odoo imajı `odoo18:latest` (test; prod `odoo18:pre-18.0.8.0.8` etiketine sabitli), ISG için ayrı imaj `odoo18:isg-18.0.1.2.8`; kaynak `/opt/odoo-docker/src/` (Dockerfile `COPY src/custom_addons` ile gömüyor). Dolayısıyla modül kodu **imaj yeniden derlenerek** (`/opt/odoo-docker`, `docker compose`) güncellenir; konteynerde `custom_addons` bind-mount yok.
- Konteynerler: `odoo18-prod` (127.0.0.1:18076, DB `olap_prod`, conf `/opt/odoo-docker/conf/odoo18-prod.conf`), `odoo18-test` (127.0.0.1:18074, DB `odoo18-test`), `odoo18-isg` (127.0.0.1:18078). DB sunucusu: `postgres-ortak` konteyneri (127.0.0.1:5434, `db_host=postgres-ortak`). Sistem PostgreSQL 16 kullanılmıyor (veri dizini yok, unit maskelendi).
- İmajdaki `l10n_tr_sovos_efatura` = repo (18.0.8.0.8, test imajı; prod eski imajda). Sunucudaki `/opt/odoo/custom_addons/l10n_tr_sovos_efatura` eski/yedek kopya, Odoo tarafından kullanılmıyor.
- Prod DB (`olap_prod`): modül **`uninstalled`** (2026-11-08 ve 2026-11-10 doğrulandı). Kurulum (`-i`) yalnızca kullanıcı onayıyla.
- `odoo18-test` autosleep (`/opt/autosleep`, 5 dk boşta → `docker stop`) tarafından durduruluyor; istek gelince `odoo18-test.olap.com.tr` üzerinden uyanır. Test öncesi konteynerin çalışıp çalışmadığına bak.
- Sunucu genelindeki Odoo işleri (servisler, ISG, wa_erp_bot …) `/root/odoo.md`'de takip ediliyor.
- `odoo` kullanıcısı root'a ait bir dizine `--logfile` yazamaz; log'u `odoo`'nun yazabildiği bir yere ver ya da servis log'una bak (`/var/log/odoo/`, saatler UTC).

## ⚠️ Eski sunucu notları (systemd dönemi — 2026-10-06)

- Eski kurulu kopya: **`/opt/odoo/custom_addons/l10n_tr_sovos_efatura`** (git deposu değil).
- 2026-10-05: sunucudaki v18.0.8.0.0 repoya alındı (18.0.8.0.1: SOAP kimlik bilgisi XML kaçışı, gelen faturada XXE önlemi).
- 2026-10-06: sunucu klasörü repodan **18.0.8.0.5**'e güncellendi (`git archive` + mevcut `services/schemas/` korundu); `odoo18-test` DB'de `-u` yapıldı. Eski kopya yedeği: `/opt/odoo/backups/l10n_tr_sovos_efatura_18.0.8.0.0_20261006_025643`. Prod DB'de `-u` yapılmadı (gerek yok: yalnızca Python değişikliği).
- Her servis conf'unda `db_name` + `dbfilter = ^<db>$` + `list_db = False` var (2026-10-06). `db_name` kaldırılırsa cron tüm DB'lerde dolaşır — test servisi prod cron'larını çalıştırır.
- Yedekleri `custom_addons` **dışında** tut (`/opt/odoo/backups/`) — klasördeki kopyalar Odoo modül taramasına karışabilir.
- GİB şema dosyaları (`services/schemas/` altı, `VERSION` hariç) repoda yok — sunucuda `setup_schemas.sh` ile kurulur. Sunucuyu repodan güncellerken mevcut `services/schemas/` korunmalı.
- Bir de sunucuda `l10n_tr_sovos_efatura.bak_20260628` yedeği var.
- **Değişiklik repoda yapılır**, sunucu repodan güncellenir; sunucuda doğrudan düzenleme yapma.

## Komutlar

```bash
# Docker düzeni (2026-11-08): kod imajda, güncelleme = imaj yeniden derleme + konteyner yeniden oluşturma
# (/opt/odoo-docker/src güncellenir → docker build -t odoo18:latest → docker compose up -d odoo18-test)
# Test DB'de -u (konteynerde, DENEME — doğrulanmadı):
docker exec -u odoo odoo18-test python3 /opt/odoo/odoo18/odoo-bin -c /etc/odoo/odoo.conf -d odoo18-test -u l10n_tr_sovos_efatura --stop-after-init
# GİB şemaları (v8): bash setup_schemas.sh UBL-TR1.2.1_Paketi.zip e-FaturaPaketi.zip
```

Konteyner adları, DB adları ve yollar sunucuda doğrulanmalı (`docker ps`, `docker inspect`). **Prod veritabanında `-u`/`-i` çalıştırmadan önce test DB'de dene ve kullanıcıya sor.**

## Kurallar ve Tuzaklar

- **GİB durum kodları tek kaynak: `services/constants.py`** (`GIB_RETRY_SAME_UUID`, `GIB_CANCEL_AND_NEW`, …). Kod setini başka dosyada tekrar tanımlama.
- Teknik hata (1101, 1103, 11xx…) → **aynı UUID** ile tekrar gönder; içerik hatası → iptal + yeni fatura. `resend_invoice_wizard` bu ayrımı yapıyor.
- Atomik numara: `ir.sequence` ile rezerve → doğrulama/gönderim başarısızsa **serbest bırak** (`x_number_status=released`), başarılıysa onayla. Akışın sırasını bozma.
- Test modunda (`x_sovos_test_mode=True`) GİB'e iletim yapılmaz; test verisinde gerçek VKN kullanma (KVKK).
- Sovos kimlik bilgileri şirket kaydında (`res.company`); koda/data XML'ine yazma. SOAP gövdesine yazılan kullanıcı girdisi `xml.sax.saxutils.escape` ile kaçışlanır.
- Dışarıdan gelen XML (gelen fatura) `resolve_entities=False, no_network=True` parser ile okunur (`services/ubl_parser.py`).
- Yeni alanlar `x_` önekli (mevcut konvansiyon). Görünüm ve model değişikliğinde `__manifest__.py` sürümünü artır.
- `dokumanlar/` (BRD, Spec, test raporu, eğitim notları, geliştirici sözlüğü) ve `kaynaklar/` (GİB durum kodları PDF, Sovos UBL-TR kataloğu, örnek API istemcisi) referanstır. `setup.exe` repodan çıkarıldı.
- Oturum sonunda `session.md`'ye kayıt düş, `task.md`'yi güncelle.
