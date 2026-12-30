# session.md — l10n_tr_sovos_efatura Oturum Günlüğü

---

## 2026-12-30 — md dosyalarının sunucu eşitlemesi

**Yapılanlar:**
- GitHub `main` (`ffc1f39`) ile sunucudaki md kopyaları karşılaştırıldı. Hem `/opt/odoo-docker/src/custom_addons/l10n_tr_sovos_efatura/` (imaj kaynağı) hem `/opt/odoo/custom_addons/l10n_tr_sovos_efatura/` (kullanılmayan eski kopya) 10 Kasım tarihli md'leri taşıyordu.
- Beş dosya (`CLAUDE.md`, `README.md`, `backlog.md`, `session.md`, `task.md`) her iki kopyada da `ffc1f39` sürümüyle değiştirildi. Önceki hâller `/opt/odoo/backups/md-src-sync-20261230/` ve `/opt/odoo/backups/md-eski-kopya-sync-20261230/` altında yedeklendi. `architect.md` ve `dokumanlar/` zaten aynıydı.
- Hash doğrulaması: iki sunucu kopyası da GitHub ile birebir aynı.

**Açık kalan:**
- Docker imajı `odoo18:latest` içindeki beş md hâlâ eski (10 Kasım). İmaj yeniden derlenmedi; bir sonraki kod derlemesiyle güncellenecek.
- `erpopenpy.powerbiegitimi.com` DNS'te çözülmüyor; sertifika 2027-01-04'te bitiyor. Kayıt eklenmezse yenilenmez. Yapılacak: webdehasi panelinde A kaydı → 95.111.242.96 (kullanıcıda, 4 Ocak 2027'den önce). Alan adı kullanılmıyorsa sertifikanın kaldırılması kullanıcı onayına bağlı.
- `isg.powerbi.com.tr` sertifikası 2027-03-11'e kadar geçerli (2026-12-30 kontrolü); önceki "31 Aralık" notu yanlıştı.

---

## 2026-12-17 — Md denetimi ve dal/imaj temizliği (7–17 Aralık)

**Yapılanlar (7 Aralık):**
- PR #14 (`docs/sunucu-notlari-20261206`): CLAUDE.md'ye `/root/odoo.md` ve `--logfile` notu. Birleşti (`75bc816`).
- PR #15 (`docs/earsiv-test-host`): task.md'ye e-Arşiv test adresi notu (`earsiv-test.fitbulut.com` DNS'te çözülmüyor). Birleşti (`313e560`).
- `sovos-h1` worktree'sinin commit edilmemiş değişiklikleri (`services/ubl_builder.py`, `tests/test_ubl_validator.py`, 61 satır diff) `~/yedekler/sovos-worktrees-20261207/` altına yedeklendi (diff ve tam `tar.gz`). Worktree kaldırıldı; yerel `fix/ticarifatura-vkn` (`3f035b9`) silindi. Değişikliklerin sahibi belirsizdi.
- `analiz/A` ve `analiz/B` worktree'leri ve yerel dalları (temiz, `3f035b9`) silindi.
- Sunucu: `odoo18:pre-docsync-20261111` (`0e8829a3e8a4`) etiketi silindi. Hiçbir konteyner kullanmıyordu, compose'da referansı yoktu. Silinen imaj geri alınamaz. Sunucudaki `/opt/odoo-docker/session.md` güncellendi (önceki hâli `session.md.yedek-20261207`).

**Yapılanlar (13 Aralık):**
- PR #16: CLAUDE.md ve task.md'deki "7 sertifika süresi dolmuş" notu düzeltildi. Süresi dolmuş sertifika yok (31 sertifika); `certbot.timer` etkin.
- Uzak dallar silindi: `claude/epic-hypatia-m35jhz` (`0dec707`, 7 commit; gelen fatura cron'unu geri alan bir `Revert` içeriyordu) ve `docs/kurulum-0.7` (`3f035b9`). Açık PR yoktu.

**Yapılanlar (17 Aralık):**
- Md dosyaları kod ve sunucu durumuyla karşılaştırıldı: sürüm, `olap_prod` `uninstalled`, `odoo18-test` `installed 18.0.8.0.8`, dosya ve sembol varlığı, cron tablosu, 12 test dosyası. Uyumsuz olanlar: CLAUDE.md başlık ve doğrulama tarihleri, "tek imaj" ifadesi (ISG ayrı imaj: `odoo18:isg-18.0.1.2.8`), task.md doğrulama tarihi, README test durumu (303 test, 2026-11-28).

**Açık:**
- Sovos test hesabı ve güncel WSDL. Talebin gönderilip gönderilmediği bilinmiyor.
- `erpopenpy` ve `nexmeet.powerbiegitimi.com` için A kaydı (`erpopenpy` 4 Ocak 2027'de bitiyor).
- `powerbiegitimi.com` ve `izmirbarkod.net.tr` 178.210.171.99'a çözülüyor; yönlendirme ya da yenileme yeri kararı bekleniyor.
- VNC 5901 kararı.
- `isg.powerbi.com.tr` 31 Aralık 2026'da bitiyor; otomatik yenileme beklenir, henüz doğrulanmadı.

---

## 2026-11-30

**Yapılanlar:**
- CLAUDE.md test komutu gerçek akışa göre düzeltildi (`/tmp/sovos_pr` artık yok). PR #11 (`fix/find-mapping-turkish`) açıldı ve T3'e bağlandı.
- Dağıtım (kullanıcı onayıyla): sunucuda kaynak `/opt/odoo-docker/src/custom_addons/l10n_tr_sovos_efatura` önce eski repo ile birebir aynı doğrulandı; 3 değişmiş dosya kopyalandı; `odoo18:latest` yeniden derlendi (82e956fe9962). Geri dönüş etiketi: `odoo18:pre-18.0.8.0.8` (eski imaj 776f391d2e7c, silinmedi). Yedek ve build logu: `/root/yedekler/sovos-18.0.8.0.8-202611300816/`.
- `odoo18-test` DB `-u l10n_tr_sovos_efatura` (yeni imaj, durmuş konteyner): `installed | 18.0.8.0.8`. Konteyner yeni imajla yeniden oluşturuldu; HTTP 200.
- Prod (`odoo18-prod`) eski imajında bırakıldı, yeniden oluşturulmadı; HTTP 200. ISG (`0e8829a3e8a4`) HTTP 200.

**Kararlar / neden:**
- Prod'a dokunulmadı: prod DB'de modül kurulu değil, SOAP doğrulanmadı.
- `odoo18:latest` etiketi artık yeni imaja işaret ediyor: prod bir sonraki yeniden oluşturmada yeni kodu alır. Bu, prod yükseltmesi kararıyla birlikte değerlendirilmeli.

**Açık sorunlar:**
- Sovos test hesabı yok; SOAP doğrulaması ve prod kurulumu bekliyor.
- Sunucuya SSH bu gün bir süre erişilemedi (port 22 ve 443 zaman aşımı), sonra normale döndü.

- PR #11 `main`'e squash ile birleşti (`1e5d50b`), kullanıcı onayıyla.
- Prod compose (`/opt/odoo-docker/docker-compose.yml`): `odoo18-prod` imajı `odoo18:pre-18.0.8.0.8`'e sabitlendi (yedek `docker-compose.yml.yedek-202611301420`). Prod konteyneri yeniden oluşturulmadı; çalışan imaj `776f…`, HTTP 200. Böylece `odoo18:latest` değişse bile prod yanlışlıkla yeni koda geçmez.
- Yerel ve uzak `fix/find-mapping-turkish` dalı silindi.

**Sıradaki adım:** Sovos test hesabı (SOAP doğrulaması); prod kurulumu (`-i`) ve prod'un yeni imaja geçmesi bu doğrulamadan sonra, ayrı onayla.

---

## 2026-11-28

**Yapılanlar:**
- `efatura.product.mapping.find_mapping`: `=ilike` kaldırıldı. Tedarikçi kayıtları Python'da `_fold` ile karşılaştırılıyor (`%`/`_` joker değil; `I/ı/İ/i` tek harf). Yeni test: `test_find_mapping_turkish_case_and_no_wildcards` (`tests/test_incoming.py`).
- Sürüm 18.0.8.0.8 (`__manifest__.py`); CLAUDE.md, README.md, task.md güncellendi.
- SOAP doğrulaması (yalnızca okuma): test endpoint'inin `?wsdl`, `?singleWsdl` ve düz URL'leri WCF yardım sayfası döndürüyor; WSDL alınamadı. Örnek istemci WSDL'leri ile kod arasındaki ad alanı ve operasyon adı farkları `task.md`'de.

**Kararlar / neden:**
- `ı` ile `i` aynı sayıldı: ALL-CAPS faturalarda `I` hangisi olduğu belirsiz; eşleme tedarikçi başına az kayıt olduğundan çakışma riski kabul edildi.
- Sunucuda `odoo18-test` ve imaj 18.0.8.0.7'de bırakıldı (`-u` ve imaj yenileme kullanıcı onayı bekliyor).

**Test:** Sunucuda geçici `sovos_ci_test` DB'sinde, imajdaki `odoo18:latest` ile `docker run --rm`; modül kodu imajdan alınıp repo dosyaları üzerine yazıldı. İlk denemede yeni test bir hata verdi (test verisinde `ISIK` ASCII, `Işık` Türkçe; `ş`→`s` eşlemesi yok) — test verisi düzeltildi, kod değişmedi. Son sonuç: `l10n_tr_sovos_efatura` 303 test, 0 FAIL (302 + yeni test). Loglarda görülen hatalar testlerin bilerek ürettiği hatalardı (mock side_effect). Geçici DB ve dizin silindi.

**Olay (kendi hatam):** Test konteynerlerini durdurmak için `docker kill` döngüsünde `--filter ancestor=odoo18:latest` kullandım; bu filtre `odoo18-prod`'u da kapsadı ve prod ~09:08'de SIGKILL (137) ile durdu. `docker start odoo18-prod` ile 09:21'de geri alındı; `/web/login` HTTP 200, DB `olap_prod`. Prod DB ve veri değişmedi. Bundan sonra konteyner işlemlerinde ad ile hedefleme kullanılacak.

**Açık sorunlar:**
- Sunucudaki `odoo18-test` ve imaj 18.0.8.0.7'de; `-u` ve imaj yenileme onay bekliyor.
- Yerelde Odoo ve Docker (WSL entegrasyonu) yok.
- Push yapılmadı; commit yalnızca yerel dalda.

**Sıradaki adım:** Onayla sunucuda `odoo18-test` `-u` (18.0.8.0.8), ardından prod kararı; SOAP için Sovos test hesabı.

---

## 2026-11-10

**Yapılanlar:**
- Sunucu salt okunur kontrol edildi (`ssh contabo`): `odoo18-test` autosleep ile durduruldu (`/opt/autosleep`, 5 dk boşta; logda 09:41, 12:57, 13:33 SLEEP kayıtları). `odoo18-prod` ve `odoo18-isg` HTTP 200. UFW varsayılanı deny; 1433/8090/8085 için kural yok; fail2ban sshd aktif, ban yok. Disk %88.
- Alan adı eşlemesi (nginx): `odoo18-prod.olap.com.tr` → `odoo18-prod`; `odoo18-test.olap.com.tr` → `odoo18-test` (127.0.0.1:7999 üzerinden uyandırma); `isg.olap.com.tr` → `odoo18-isg-yeni`; `odoo-test.olap.com.tr` nginx'te yok.
- `odoo18-test` DB'de modül `installed|18.0.8.0.7`; `olap_prod` `uninstalled` (değişmedi).
- PR #8 (SOAP şema notu, yalnızca `task.md`) squash ile `main`'e birleşti.
- `CLAUDE.md`, `task.md`, `README.md` güncellendi: `main`'deki `CLAUDE.md` 18.0.8.0.5 diyordu. PR #9 `main` ile çakıştı, yeniden base alınıp çözüldü, squash ile birleşti.
- PR #5 (`docs/kurulum-0.7`, 2026-10-07, eski ve çakışan) kapatıldı; dal birleşmedi (uzak dal 2026-12-13'te silindi).
- Birleşmiş dallar silindi: uzak `docs/sovos-soap-analiz`, `test/gelen-fatura`, `fix/gelen-fatura-cron`, `fix/eslesme-sihirbazi-doviz`, `docs/md-guncelleme-20261110`; yerel `docs/sovos-soap-analiz`, `docs/md-guncelleme-20261110`.
- Tüm md dosyaları gözden geçirildi: `architect.md` (dosya ve cron listesi repoyla uyumlu, değişiklik yok), `backlog.md` (roadmap dokümanı artık repoda; not düzeltildi), `session.md` (bu kayıt), `task.md`, `CLAUDE.md`, `README.md`.

**Kararlar / neden:**
- Root `claude` süreçleri (PID 1565460, 2223229, 3927474) kullanıcıya ait: dokunulmadı.
- VNC 5901 tüm arayüzlerde dinliyor (UFW ile dışarıdan kapalı); durdurma ya da localhost'a bağlama kararı kullanıcıda, uygulanmadı.
- `odoo18-test` autosleep ayarı değiştirilmedi; uyandırma/istisna kararı kullanıcıda.

**Açık sorunlar:**
- Gerçek Sovos testi yapılmadı; Sovos test hesabı yok, SOAP ad alanı ve operasyon adları resmi örnek şemayla uyuşmuyor.
- Prod'a Sovos kurulumu ertelendi (test ve SOAP doğrulamasına bağlı).
- `claude/epic-hypatia-m35jhz` dalı (2026-10-07, birleşmemiş): sahibi belirsiz, o zaman dokunulmadı. 2026-12-13'te silindi (SHA `0dec707`).
- Bu oturumda modül testleri yeniden çalıştırılmadı; son sonuç 2026-11-09 kaydı (302 test, 0 hata).

**Sıradaki adım:** Sovos test hesabı sağlanırsa `test_connection` ve WSDL doğrulaması; VNC ve autosleep kararları.

---

## 2026-11-08 / 11-09

**Yapılanlar:**
- Sunucu (Contabo) salt okunur incelendi: Odoo Docker konteynerlerinde (`odoo18-prod`, `odoo18-test`, `odoo18-isg`), DB `postgres-ortak`'ta. Sunucudaki `/opt/odoo/custom_addons` kopyası Odoo tarafından kullanılmıyor; imajdaki kod repoyla içerik olarak birebir aynı (18.0.8.0.7). `CLAUDE.md` sunucu bölümü Docker düzenine göre güncellendi.
- Sistem PostgreSQL 16 birimi (veri dizini yok, `failed`) maskelendi.
- UFW: stale 1433 ve 8090 kuralları silindi; kaynak IP'li iki 1433 kuralı da sonradan silindi. 5901 (VNC) ve 8085 kuralları başka bir oturumca kaldırılmış (ben değil), VNC artık dış dünyadan kapalı, port hâlâ dinliyor.
- fail2ban (sshd jail, 5 deneme / 10 dk → 1 saat ban) kuruldu.
- `olap_prod` incelendi: boş Odoo kurulumu (`base` + yardımcılar), `account`/`l10n_tr` yok, son yazma 25 Haziran 2026. Yedek alındı: `/opt/odoo/backups/olap_prod_pre_sovos_install_20261108_1247.dump`. Prod'a Sovos kurulumu **yapılmadı** (karar: test ortamında kalacak).
- `odoo18-test` üzerinde `l10n_tr_sovos_efatura -u` başarılı (18.0.8.0.7, installed).
- Test: temiz DB `sovos_ci_test` ilk koşuda 252 testten 4'ü başarısız (gelen fatura; pasif TRY test kurulumu). `tests/test_incoming.py` `setUp`'ında TRY aktifleştirildi → aynı DB'de **302 test, 0 failure / 0 error**. Geçici DB silindi.
- PR #6 (`fix/test-incoming-try-active`) squash ile `main`'e birleşti (c30094c).

**Kararlar / neden:**
- Prod Sovos kurulumu test sonuçlarına ve gerçek Sovos testine bağlı olduğu için ertelendi.
- Konteynerler: `odoo18-test` bir dış `docker stop` ile 08:41 UTC'de durdu (bizden değil); kullanıcı onayıyla yeniden başlatıldı. Kaynağı tespit edilemedi; root'ta çalışan `claude` süreçleri (PID 1565460, 2223229, 3927474) şüpheli, dokunulmadı.

**Açık sorunlar:**
- Gerçek Sovos testi yapılmadı: test hesabı bilgisi yok, SOAP şema uyuşmazlığı çözülmedi (`task.md`).
- Sunucu diski %91 dolu.
- Root `claude` süreçlerinin kime ait olduğu belirsiz.

**Sıradaki adım:** Sovos test hesabı ile `test_connection`; şema uyuşmazlığı; ardından prod kararı.

---

## 2026-10-07

- PR #3 (gelen fatura cron'u, 18.0.8.0.6) `main`'e birleştirildi.
- 18.0.8.0.7 (dal `fix/eslesme-sihirbazi-doviz`): eşleme sihirbazı artık faturanın satırlarıyla açılıyor (öneri ön dolu); pasif / tanımsız para birimli gelen fatura TRY'ye düşmüyor, 'pending' + not. 302 test geçti (geçici `sovos_ci7_test` DB, test sonrası silindi; `odoo18-test` servisi durdurulmadı — `--no-http`).
- Sunucu henüz 18.0.8.0.5'te; 0.6 + 0.7 birlikte kurulacak.

---

## 📍 Önceki durum — 2026-10-06 sonu (geçmiş kayıt)

**Biten:** v8 repoya alındı → 18.0.8.0.5 (güvenlik + Odoo 18 uyumu + test düzeltmeleri); 229 test geçti; sunucu klasörü
güncellendi (yedek `/opt/odoo/backups/l10n_tr_sovos_efatura_18.0.8.0.0_20261006_025643`); prod/test yeniden başlatıldı;
sunucu conf sıkılaştırması (db_name/dbfilter/list_db, http_interface 127.0.0.1, proxy_mode, admin_passwd), PostgreSQL ufw + hostssl.

**Açık:**
1. DNS A kayıtları + SSL yenileme (kullanıcı panellerde yapacak) — ayrıntı `task.md`.
2. Ollama/VNC/Docker 8090/8080 kullanımı — kullanıcı bilgisi bekleniyor.
3. Gelen fatura testleri; sunucu kopyasını git ile yönetme; `bak_20260628` kararı; PR merge.

**Not:** `/root/odoo_admin_passwd_20261006_032503.txt` kullanıcı kaydedip silecek.

---

## 2026-10-05

**Yapılanlar:**
- Şablondan üretilmiş çalışma dosyaları kod okunarak yeniden yazıldı.

**Tespitler:**
- Repo 18.0.6.0.0; sunucuda prod/test Odoo'nun yüklediği kopya 18.0.8.0.0 ve git dışında.
- Repoda GİB şema dosyaları yok (yalnız `VERSION`), `.pyc` izleniyor.

**Kontroller (repo v6):**
- Kodda/geçmişte gizli bilgi yok; test VKN'leri sahte; örnek API istemcisi zip'inde kimlik bilgisi yok.
- Düzeltildi: `tests/test_ubl_validator.py` iki `with ... \\` bloğunun ortasındaki yorum satırı yüzünden dosya hiç yüklenmiyordu.
- Düzeltildi: Sovos kullanıcı/şifresi SOAP XML'ine kaçışsız yazılıyordu (`&`, `<` içeren şifre isteği bozar) → `xml.sax.saxutils.escape`.
- `.gitignore` eklendi, izlenen `.pyc` kaldırıldı.
- Odoo test çatısı bu ortamda yok; yalnız sözdizimi kontrolü yapıldı.

**v8 taşıma (aynı gün, kullanıcının yüklediği `sovos_v8.zip` ile):**
- Ham v8 ayrı commit olarak alındı; sonra düzeltmeler ayrı commit.
- Tarama: kimlik bilgisi, gerçek VKN, iç IP yok; tüm `.py`/`.xml` sözdizimi temiz (v8'de test sözdizimi hatası zaten yoktu).
- Kararlar: GİB şemaları repoya alınmadı (yılda 1–2 güncelleme, `setup_schemas.sh` var); `setup.exe` çıkarıldı (modül kullanmıyor); sürüm 18.0.8.0.1.
- Yeni bulgu: `services/ubl_parser.py` tedarikçi XML'ini varsayılan lxml parser ile okuyordu; `resolve_entities=True` ile yerel dosya sızıntısı lokal olarak gösterildi → güvenli parser.
- Odoo test çatısı bu ortamda yok; testler sunucuda çalıştırılmalı.

**Test çalıştırma (sunucuda, v8.0.0 kodu):**
- `odoo18-test` DB: 194/194 hata — `product_template.sale_line_warn` NOT NULL (DB ortam sorunu, kod değil). Temiz DB (`sovos_ci_test`) önerildi.
- `sovos_ci_test`: 194/194 hata — `account.account.company_id` Odoo 18'de yok (`company_ids`). Testlerde 5 yer + **canlı kodda** `services/incoming_matcher.py::find_expense_account` düzeltildi → 18.0.8.0.2.

- PR kodu + l10n_tr ile 3. çalıştırma: 58 geçti, 6 failure, 130 error. Kökler:
  - 114: testler `l10n_tr_sovos_efatura.*` yolunu yamalıyordu → `odoo.addons.l10n_tr_sovos_efatura.*`.
  - 12: Odoo 18'de kayıt üzerinde `patch.object(record, ...)` yapılamaz → `patch.object(type(record), ...)`.
  - Wizard testleri eski API'ye göre yazılmıştı (`x_confirm_cancel`, `new_uuid`); kod (canlı) esas alındı:
    `gib_portal_confirmed`, `new_invoice` → iptal yönlendirmesi; 'sent' TICARIFATURA iptal blokajı (DÜZELTME #3) için yeni test.
  - Kod: e-Arşiv iptalinde boş gerekçe artık API'ye gitmeden UserError (GİB kuralı). → 18.0.8.0.3
  - 5 AssertionError'ın ayrıntısı bir sonraki çalıştırmada görülecek.

**Sıradaki adım:** `/tmp/sovos_pr`'de `git pull` + testleri yeniden çalıştır.

- 6. çalıştırma: 195 testte 18 failure + 11 error. Düzeltmeler (18.0.8.0.4):
  - **Kod:** kur farkı sihirbazı `copy()` yerine `create()` (Odoo 18'de satır/hesap sorunu);
    cron `_cron_run_for_all_companies` görevi `with_company(company)` ile çalıştırıyor;
    1163 (mükerrer UUID) da admin'e bildiriliyor (1104 gibi, tüm GIB_CANCEL_AND_NEW).
  - **Test:** `_create_sent_invoice` benzersiz numara/UUID; var olmayan `SovosInvoiceService.cancel_invoice`
    yamaları kaldırıldı; satırsız muhasebe fişine dengeli satır; şirket 2'ye hesap planı;
    e-Arşiv senaryosu açık; cron testleri `_sync_incoming_for_company` adıyla; 1215 testi
    düzeltilmiş davranışa (status 'sent', tek bildirim); retry seti testi constants.py tek kaynak;
    VKN cron testi yalnızca test partnerına bakıyor; send_ubl testi DocData ZIP içeriğine bakıyor;
    DocumentCurrencyCode testi TRY'yi açıkça veriyor; ID format testi `cbc:ID` filtresi.
  - **Açık (karar bekliyor):** test_atomic_number'daki 6 test `x_number_status='released'`
    bekliyor; ancak `raise UserError` tüm transaction'ı geri aldığı için hata/serbest bırakma
    bilgisi üretimde de kalıcı olmuyor. Tasarım kararı kullanıcıya soruldu.

- 7. çalıştırma (18.0.8.0.4): **6 failure + 1 error / 195** (29'dan düştü). Kalanlar ve çözüm (18.0.8.0.5):
  - test_section_lines_excluded…: section satırı posted faturaya ekleniyordu → önce ekle, sonra posted.
  - test_atomic_number 6 test: 'released' kalıcı olamaz (UserError → rollback). İncelenen
    "ayrı cursor ile kaydet" seçeneği **reddedildi**: ana transaction fatura satırını kilitlediği
    için ayrı cursor UPDATE'i kendini bekler (kilitlenme), aynı istekte oluşturulan faturayı ise hiç göremez.
    Karar: akış ve sıra değişmedi; testler gerçek garantiyi doğruluyor (numara faturada kalmaz,
    fatura draft, 'sent' olmaz). Kod: doğrulama hatasında ilk 5 hata UserError mesajında
    gösteriliyor (alan/ek rollback'te kaybolduğu için).
  - Bilinen sınırlama: hata yolunda doğrulama XML eki ve x_validation_errors kalıcı değil (task.md).

- 8. çalıştırma (18.0.8.0.5, `sovos_ci_test`, temiz DB + l10n_tr): **tüm testler geçti** —
  `odoo.tests.stats: l10n_tr_sovos_efatura: 229 tests 126.26s` (alt testler dahil), failure/error yok.
  Log'daki 2 ERROR satırı testlerin bilerek ürettiği kayıtlar (cron "Şirket 1 hatası", XPath beklenmedik hata).

**Sıradaki adım:** Sunucu kopyasını repodan güncelle — ⚠ `odoo18-prod` ve `odoo18-test` aynı klasörü
yüklüyor; klasör değişince prod da yeni Python kodunu yeniden başlatmada/worker yenilemede alır.
18.0.8.0.0 → 18.0.8.0.5 arasında alan/görünüm değişikliği yok (yalnızca Python), yine de prod `-u` kullanıcı onayıyla.

- **Sunucu güncellendi (kullanıcı onayıyla):** `/opt/odoo/custom_addons/l10n_tr_sovos_efatura` → 18.0.8.0.5
  (19 GİB şema dosyası korundu; `kaynaklar/*.xlsx` taşındı; `setup.exe` yalnızca yedekte).
  Yedek: `/opt/odoo/backups/l10n_tr_sovos_efatura_18.0.8.0.0_20261006_025643`.
  `odoo18-test` DB `-u` → `installed|18.0.8.0.5`, iki servis active. Log'daki tek ERROR
  ("Importing test framework…") bu modülden değil, custom_addons'taki başka bir modülden.
  Prod: workers=4 → işçiler yenilendikçe yeni Python kodu devreye girer; prod DB'de `-u` gerekmiyor.
  - `odoo18-prod` kullanıcı tarafından yeniden başlatıldı → active; journalctl'de ERROR/CRITICAL yok (logfile ayrıca kontrol edilecek).
  - Prod log (`/var/log/odoo/odoo18-prod.log`, `grep -a` gerekli — dosyada binary karakter var): yeniden
    başlatma sonrası modülle ilgili hata yok; `olap_prod` registry'si ilk istekte yüklenecek.
  - **Modül dışı bulgular (kullanıcıya bildirildi, onay bekliyor):** prod servisinde `dbfilter`/`list_db` yok →
    prod tüm DB'leri (odoo18-test, sovos_ci_test, isg) sunuyor ve `/web/database/manager` internetten erişilebilir
    (Haziran'da "Database creation error"); port dışa açık (TLS tarayıcıları). Öneri: `list_db = False`,
    `dbfilter = ^olap_prod$`, güçlü `admin_passwd`, portları 127.0.0.1 + nginx HTTPS. `isg` DB'de 31 isg_* modülü eksik.
  - **Düzeltme:** prod conf'ta `dbfilter = olap_prod` zaten vardı (web tarafı kısıtlıydı). Asıl sorun cron: `db_name`
    olmadığı için Odoo cron'u tüm DB'lerde dolaşıyordu — prod servisi odoo18-test/isg/sovos_ci_test cron'larını,
    **test servisi de `olap_prod` cron'larını** çalıştırıyordu (test log'unda dakikada bir `dbname=olap_prod` bağlantısı).
  - **Uygulandı (kullanıcı onayıyla, conf yedekleri `/etc/odoo/*.conf.bak_*`):**
    prod → `db_name = olap_prod`, `dbfilter = ^olap_prod$`, `list_db = False`;
    test → `db_name = odoo18-test`, `dbfilter = ^odoo18-test$`, `list_db = False`. İki servis yeniden başlatıldı, active;
    prod login 200, `/web/database/manager` "disabled by the administrator".
  - Kalan: Odoo portlarını 127.0.0.1'e bağla + nginx HTTPS; `admin_passwd` gücünü kontrol et; `sovos_ci_test` DB'sini sil; `isg` DB eksik modüller.
  - Sunucu ağ incelemesi: ufw varsayılan deny → Odoo portları (8074-8077) dışarıdan kapalı; nginx upstream'leri
    127.0.0.1:8076/8074. **Uygulandı:** 5432 ufw kuralı "Anywhere" yerine pg_hba'daki 4 IP'ye daraltıldı;
    `152.55.176.240` satırı `host` → `hostssl` (yedek `/root/pg_hba.conf.bak_20261006`).
    Bekleyen (kullanıcı kararı): Ollama 11434 kimlik doğrulamasız açık, VNC 5901 açık, Docker 8090 ufw'yi atlıyor,
    8080 (python3) bilinmiyor, 1433'te dinleyen yok; Odoo `http_interface = 127.0.0.1` + `proxy_mode = True` + yeni `admin_passwd` (14 kr.).
  - **Uygulandı (`/root/odoo_harden.sh`, conf yedekleri `*.conf.bak_20261006_032503`):** prod+test conf'a
    `http_interface = 127.0.0.1`, `proxy_mode = True`, servis başına yeni 43 karakterlik `admin_passwd`
    (`/root/odoo_admin_passwd_20261006_032503.txt`, kullanıcı kaydedip silecek). 8074-8077 yalnızca 127.0.0.1;
    nginx üzerinden prod/test `/web/login` 200.
  - **Modül dışı bulgu:** `odoo18-prod/test.olap.com.tr` Let's Encrypt sertifikalarının süresi 2026-09-23'te dolmuş;
    certbot.timer çalışıyor ama 7 yenileme başarısız; alan adları sunucudan DNS'te çözülmüyor (yenileme bu yüzden başarısız olabilir).
  - DNS teşhisi: ana alan adları aktif ama bölgelerde bu sunucuya (95.111.242.96) giden alt alan adı A kayıtları yok —
    olap.com.tr (mirahosting, SOA 2026-07-23): odoo18-prod/odoo18-test/odoo-test; dehateknikservis.com (Wix, 2026-09-02):
    api/fretflow; powerbiegitimi.com (webdehasi, 2026-08-31): erpopenpy/nexmeet. Çözüm DNS panellerinde (sunucudan yapılamaz);
    kayıtlar eklenince `certbot renew && systemctl reload nginx`.

- **Durum kontrolü + PR birleştirme (kullanıcı onayıyla):**
  - Sürümler: repo dalı, sunucu klasörü ve `odoo18-test` DB → 18.0.8.0.5; GitHub `main` 18.0.6.0.0'da kalmıştı.
  - **Yeni bulgu:** `olap_prod` DB'de modül `uninstalled` — prod servisi kodu yüklüyor ama modül prod'da kurulu değil
    ("prod DB'de `-u` gerekmiyor" notu bu yüzden de geçerli). Prod'da kullanım için `-i` ve kullanıcı kararı gerekiyor (task.md).
  - PR #1 `main`'e birleştirildi (merge commit; dal geçmişi korundu).

- **Gelen fatura testleri (dal `test/gelen-fatura`):** `tests/test_incoming.py` — 45 test; `sovos_ci_test`'te `-u` ile
  tüm paket **288 test, failure/error yok** (`odoo18-test` servisi durdurulmadan, `--http-port=8099`).
  - Testler yazılırken bulunan hatalar (kod değiştirilmedi; task.md + `/root/ISLISTESI.md` Aktif 6–8):
    gelen fatura cron'u `get_inbound_list()`'i tarihsiz çağırıyor → her çalışmada TypeError;
    eşleme sihirbazı `line_ids` üretmiyor → öğrenen tablo arayüzden hiç dolmuyor;
    `_find_currency` pasif dövizi bulamıyor → dövizli fatura TRY kaydoluyor.
  - Testler mevcut davranışı doğruluyor; bu hatalar düzeltilince ilgili testler (autospec, sihirbaz satırları) eklenecek.

- **PR #2 birleştirildi; gelen fatura cron düzeltmesi (dal `fix/gelen-fatura-cron`, 18.0.8.0.6):**
  - `_sync_incoming_for_company`: `x_sovos_last_fetch_date` (önceden tanımlı ama kullanılmayan alan) → bugün, gün gün
    `get_inbound_list(gün, gün)`. Kararlar: tarih = "sonraki çalışmanın başlangıç günü (dahil)" — son gün her çalışmada
    yeniden sorgulanır (gün içinde yeni belge düşer; mükerrer UUID atlanır); ilk çalışma 7 gün (alan yardım metnindeki VUK notu);
    üst sınır yok (cron uzun süre durursa atlanan gün kalmasın); işlenemeyen faturası olan gün ilerletilmez → otomatik tekrar;
    fatura başına `cr.savepoint()` (DB hatası diğer faturaları bozmasın — testte `SELECT 1/0` ile doğrulandı); "bugün" Europe/Istanbul.
  - SSS 10: GetUblList tarihi gelen belgenin Sovos'a düştüğü tarihtir (fatura tarihi değil), en fazla 1 gün; SSS 5: aralık
    dakika cinsinden denetleniyor. Örnek istemci XSD'sinde FromDate/ToDate `xs:dateTime` → `T00:00:00`–`T23:59:59` gönderiliyor.
  - **Yeni bulgu:** örnek istemci şeması ile modülün SOAP istekleri (ad alanı, mesaj/alan adları, kimlik doğrulama) uyuşmuyor;
    test servisinin WSDL'i dışarıya açık değil, prod adresi yanıt vermiyor; `odoo18-test`'te Sovos kullanıcısı tanımlı şirket yok →
    cron bugüne kadar hiç çalışmamış, istemci gerçek Sovos'la hiç denenmemiş. task.md + `/root/ISLISTESI.md`.
  - `sovos_ci_test`: **297 test, failure/error yok**; dış istek denemesi 2 → 0.

---

## Önceki Çalışmalar

- **2026-06-23** — Sunucuda v8 (repoya işlenmedi).
- **2026-06-07 → 06-11** — İlk commit ve v6 Final yüklemeleri.

---

### Kayıt Şablonu

```markdown
## YYYY-AA-GG
**Yapılanlar:** ...
**Kararlar / neden:** ...
**Açık sorunlar:** ...
**Sıradaki adım:** ...
```
