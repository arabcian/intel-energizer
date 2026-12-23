# Devir: Intel Energizer, Ryzen Curve Optimizer, NVIDIA Curve Optimizer

Benimle Türkçe konuş.

## Geçmiş
1. **İlk oturum:** Üç repo için 14 hata bulgusu verdim. Intel 1. madde (güç limiti kilidi ile termal alarm çakışması) bilerek atlandı, kalan 13 bulgu düzeltildi.
2. **İkinci oturum (bu rapor):** O oturumun açık kusurları (Intel 1–3, NVIDIA 4) ve devir raporundaki tüm iddialar kodda doğrulandı. Doğrulanan kusurlar düzeltildi ve `main` dalları ileri sarıldı.
   Aynı oturumda kalan dört madde de düzeltildi: Intel 1 (ilk oturumda atlanmıştı), NVIDIA `write --global --dry-run` doğrulaması, NVIDIA deneme profilinin okunma anı ve Ryzen polkit. Ryzen polkit kapsamına wheel/sudo grubu olmayan dağıtımlar da dahil.

## Repolar ve güncel durum (2026-12-23)
| Repo | `main` | Bu oturumun commit'leri |
|---|---|---|
| `arabcian/intel-energizer` | `2905de8` | `68cde99`, `343f6be`, `2905de8` (+ bu rapor) |
| `arabcian/nvidia-curve-optimizer` | `d0df060` | `3489c63`, `1148bb9`, `d0df060` |
| `arabcian/ryzen-curve-optimizer` | `5ca24a5` | `b5816a6`, `5ca24a5` |

- Bu oturumun işi üç repoda da `claude/laughing-meitner-incxbr` dalında ve `main` ile aynı commit'te.
- Önceki oturumun `claude/inspiring-bohr-pfg9h0` dalı yalnızca ryzen ve nvidia uzak repolarında duruyor.
- Hiçbir repoda `experimental` dalı yok. PR açılmadı. Çalışma ağaçları temiz.

## İlk oturumda yapılanlar (kodda doğrulandı)
**Intel (2–5)**
- 2: Tam uygulamalar geri almalı (`apply_atomic`), en fazla 3 deneme. Açılış koruması `/var/lib/intel-energizer/boot-guard.json` dosyasını kullanıyor, `GUARD_SETTLE` 60 sn (`src/intel_uv_daemon.rs`).
- 3: Firmware değerleri ilk yazmadan önce `/run/intel-energizer/intel-stock.json` dosyasına kaydediliyor. Pil geçişi ve `reset` bu değerleri geri yüklüyor (`stock_profile`, `reset_profile`).
- 4: `status`, `msr.allow_writes` ayarını değiştirmiyor (`allow_writes_state`).
- 5: Arama, stres sonrasında ofsetin hâlâ etkin olduğunu doğruluyor (`candidate_active`, `src/intel_uv_search.rs`).

**Ryzen (1–4)**
- 1: En düşük `ryzen_smu` sürümü 0.1.9 (`src/smu.rs`, `MIN_DRIVER`).
- 2: Per-core CO Search, çevrimdışı CPU veya boşluklu/sırasız `core_id` varsa reddediyor (`gui/src/slotmap.h`, `gui/src/cosearchdialog.cpp`).
- 3: `health-reader` eklendi (`src/health.rs`, `src/bin/health-reader.rs`, `install.sh`, polkit policy ve kuralı).
- 4: Başarısız yazmadan sonra `co-state.json` `unknown` veya `reset` oluyor (`src/main.rs`).

**NVIDIA (1–5, `crates/nvcurve/src`)**
- 1: Geri alma, NVAPI ve NVML indekslerini birlikte taşıyan `Target` kullanıyor (`profiles/apply.rs`).
- 2: Çekirdek sınırı eğriden önce yazılıyor. Sınırsız profilde eski sınır en son kaldırılıyor.
- 3: Autoload GPU yazma hatası çıkış kodu 70 veriyor (`AUTOLOAD_WRITE_FAILED`, `RestartPreventExitStatus=70`). `run_autoload` boot guard'ı kendisi kontrol ediyor.
- 4: CLI dry-run'ları düzeltildi (`write --global --dry-run` doğrulaması hariç). Doğrudan `write` geri okuması tutmazsa önceki eğri yükleniyor.
- 5: Deneme sonu VRAM ofsetini de sıfırlıyor (`ops.rs`: `reset_trial_verified`). VRAM kilidi ve güç limiti için bu oturumdaki değişikliğe bakın.

## Bu oturumda düzeltilenler
**Intel `68cde99`, `343f6be`**
- **Yanlış karantina:** Daemon 60 sn dolmadan temiz durursa (SIGTERM/SIGINT ile kapatma veya yeniden başlatma) guard dosyasını siliyor. Aynı açılışta yeniden başlarsa (`Guard::SameBoot`) zamanlayıcıyı yeniden kuruyor.
- **Karantinadan çıkış:** Guard dosyası silinince karantina daemon'u yeniden başlatmadan kalkıyor.
- **Karantina kalkınca yeni guard:** Karantina iki yoldan kalkabiliyor: yapılandırma dosyasının içeriği değişince veya guard dosyası silinince. İkisinde de bu açılış için guard yazılıyor (`arm_guard()`). Aynı ayar yine kilitlenirse hemen sonraki açılış karantinaya giriyor.
- **MCHBAR:** Profiller varsayılan olarak `mchbar: true` ile MCHBAR kopyasına da yazıyor. Etkin limit iki kopyanın küçüğü olduğu için `reset` profilin düşük limitini yürürlükte bırakıyordu. Düzeltme:
  - MCHBAR'ın ilk değeri stok dosyasına `"mchbar"` anahtarıyla kaydediliyor. Bu kayıt hem aynalama hem `mchbar_disable` yazımından önce yapılıyor.
  - Yeni alan `Profile.mchbar_raw` ve yeni adım `power.mchbar_stock` bu değeri geri yazıyor.
  - `reset` her zaman geri yüklüyor. Kaynak değişiminde yalnızca yeni kaynağın profili MCHBAR'a kendisi yazmıyorsa geri yükleniyor (`full_apply_with`).

**Intel `2905de8` (Intel 1: güç limiti kilidi ile termal alarm çakışması)**
- Kilitli `MSR_PKG_POWER_LIMIT` (lock_power veya firmware) sıfırlamaya kadar düşürülemiyor. Buna rağmen alarm her döngüde başarısız bir yazma deniyor, temizlenince de kilitli değeri geri yüklemeye çalışıyordu.
- Helper, `daemon.alarm` ile `lock_power`'ı birlikte içeren açılış yapılandırmasını kaydetmeyi reddediyor (`boot_within_gui_floor`).
- Daemon'un yüklemesi (`parse_boot`) değişmedi: orada reddetmek mevcut bir dosyanın undervolt'unu da düşürürdü.
- Daemon alarm tetiklenince limitlerin kilitli olduğunu bir kez yazıyor. Kilitliyken hiçbir şey yazmıyor ve düşürmediği bir şeyi geri yüklemiyor.

**NVIDIA `3489c63`, `d0df060` (deneme sonu)**
- Önceden VRAM kilidi ve güç limiti koşulsuz sıfırlanıyordu. GUI profilleri güç limitini hiç vermiyor, bu yüzden deneme sonu cTGP/Dynamic Boost'u eziyor ve kullanıcının VRAM kilidini siliyordu.
- Şimdi helper, başarılı her GUI uygulamasından sonra profilin hangi ekleri ayarladığını root'a ait `/run/nvcurve-gui/nvcurve_trial_extras_<gpu>.json` dosyasına yazıyor (`note_trial_extras`, `trial_extras`).
- Deneme sonu bu notu okuyor (`read_trial_extras`), profil dosyasını okumuyor. Not yoksa veya okunamıyorsa her şey eskisi gibi stoka dönüyor. USAGE.md güncellendi.
- `3489c63`'teki "GUI profil adını gönderir" yaklaşımı `d0df060` ile geri alındı. GUI artık o commit'ten önceki haliyle aynı.

**NVIDIA `1148bb9` (`write --global --dry-run`)**
- Önizleme `--global` için hiçbir doğrulama yapmıyordu. Şimdi eğriyi okuyor (root gerekir, hiçbir şey yazılmaz), aynı noktaları seçiyor ve aynı doğrulamayı çalıştırıyor.
  - "Denemeden önceki değerlere dön" önerisi uygulanmadı: NVML VRAM kilidi aralığını okuyamıyor ve eğri de bilinçli olarak stoka dönüyor.
- **Statik testler:** `tests/nvcurve_safety_static_test.py`, `56d9608`'den beri 3 testte kırıktı. Nedeni, o commit'teki bilinçli değişikliklerle eskiyen 4 metin eşleşmesiydi. Testler yeni sıralamaya göre güncellendi. Eski "çekirdek sınırı en son yazılır" kuralının gerekçesi git geçmişinde bulunamadı.

**Ryzen `b5816a6`**
- `PhysCore::coreId` park edilmiş CCD için açıkça `std::nullopt` yapıldı. Bu `-Wmissing-field-initializers` uyarısını susturuyor, davranış değişmedi.

**Ryzen `5ca24a5` (polkit)**
- Salt okunur `health-reader` artık yalnızca yerel etkin oturumdaki yöneticiye parolasız.
  - Diğer yerel etkin oturumlar `auth_admin_keep` alıyor: bir kez parola, sonra polkit'in önbellek süresi.
  - Uzak oturumlar her seferinde parola giriyor.
  - Policy varsayılanı (hiçbir kural eşleşmezse) de `auth_admin_keep`.
- Yönetici grupları artık sabit değil: kurala `@ADMIN_GROUPS@` olarak yazılıyor.
  - `install.sh` mevcut gruplar arasından `wheel`, `sudo` ve `admin`'i buluyor. `--admin-group=G1,G2` veya `RCO_ADMIN_GROUPS` bu listeyi değiştiriyor.
  - Grup adları doğrulanıyor ve yükseltmede kurulu kuraldaki gruplar korunuyor.
  - Hiç grup yoksa kurulum uyarı basıyor ve kimse parolasız değil. Bu durum, Seviye 1'in yönetici izninde de geçerli.
  - README güncellendi.

## Rapor düzeltmeleri
- Intel `intel_cpustress` "takılması" hata değildi: optimize edilmemiş test profilinde ağır stres testleri yavaş çalışıyordu. `main`'deki `[profile.test] opt-level = 2` bunu çözmüş, test şimdi yaklaşık 45 sn sürüyor.
- Önceki raporda incelenmedi denen `claude/kind-shannon-9wltut` farkı incelendi. İçeriği: test optimizasyonu, CLI'da NaN/inf reddi, CLI `apply` yollarında `apply_atomic` ve geri alma çıktısı, `probe_uv_lock`'ta kilitli okuma. Bu oturumun düzeltmeleriyle çakışmıyor.

## Bilinçli kararlar (kullanıcı onaylı veya gerekçeli)
- **Temiz duruşta guard silinir (kullanıcı onayladı).** Bedeli şu: sistem kararsız ama hâlâ açıkken kullanıcı 60 sn içinde normal yoldan yeniden başlatırsa sonraki açılış korumasız kalır. Kilitlenme SIGTERM göndermediği için korunmaya devam ediyor.
- Intel `reset` atomik değil: tek bir kilitli alan voltaj sıfırlamasını geri almasın.
- `allow_writes=off` iken Intel `status` mailbox okumaları hata verir. Mailbox 0x150 okuması da yazma gerektirdiği için `Msr::open(true)` korunmalı.

## Bilinen sınırlar
- **Intel MCHBAR:**
  - Stok değeri yalnızca bu araç o açılışta MCHBAR'a ilk kez yazmadan önce kaydediliyor. Kopya kilitliyse yazılmıyor ve kaydedilmiyor.
  - `/run` yeniden başlatmada silindiği için kayıt her açılışta yeniden oluşuyor.
- **Intel alarm:**
  - Hem alarm hem `lock_power` içeren mevcut bir dosya daemon'da hâlâ yükleniyor. Bu durumda alarm yalnızca bir kez günlüğe yazıyor.
  - Alarm limitleri düşürdükten sonra kilitleyen bir tam uygulama gelirse, alarm temizlenirken geri yükleme bir kez hata veriyor.
- **NVIDIA deneme notu:**
  - Not yalnızca helper'ın GUI uygulamalarında yazılıyor. CLI ve autoload yazmıyor; deneme de yalnızca GUI'de var.
  - Not yazımı başarısız olursa aynı GPU için daha eski bir not kalabilir ve deneme sonu o notu kullanır.
- **NVIDIA dry-run:** `write --global --dry-run` artık root istiyor, çünkü canlı eğriyi okuyor.
- **Ryzen polkit:**
  - Yönetici olmayan yerel kullanıcıya uzun bir CO Search sırasında, polkit'in önbellek süresi (genellikle 5 dk) doldukça yeniden parola sorulabilir.
  - Kural polkit'in gerçek JS motorunda değil, node ile taklit edilerek sınandı. Kullandığı `Array.prototype.some` ES5'tir.
- **NVIDIA 2:** "Etkin sınırı kesin geri okuma" yapılmadı. NVML'de kilitli saat aralığını okuyan bir çağrı yok. Sınır yazıldıktan sonra eğri başarısız olursa önceki eğriye değil stoka dönülüyor.
- **Ryzen:**
  - Per-core arama `core_id` boşluklu CPU'larda çalışmaz. Slotu `core_id`'den türetmek donanımda doğrulanmadı.
  - `health-reader boots` yalnızca mevcut açılışı veriyor, GUI önceki açılışı doğrulayamıyor.
- **Bildirilen ölü kod/uyarı:** NVIDIA root-helper'da kullanılmayan `gpu` import uyarısı var; normal derlemede de çıkıyor. Önceden vardı, dokunulmadı.

## Test durumu
- **Intel:** Tam `cargo test` geçti: kütüphane 54, `intel-cpustress` 19 (+1 ignored). `cargo build --bins` uyarısız.
  - `intel-uv-helper` 3 test. Alarm + kilit reddi testi yeni; düzeltmeden önce kırılıyordu.
  - Alarm döngüsünün çalışma zamanı davranışının birim testi yok.
  - MCHBAR için 2 yeni test var. Düzeltme kaldırılınca ikisi de kırılıyor.
  - Guard davranışının birim testi yok, çünkü root dosyalarına ve açılış kimliğine bağlı. Yalnızca saf `guard_verdict` testi var.
- **NVIDIA:**
  - `cargo test --workspace`: 56 test geçti, `trial_extras` testi dahil.
  - Statik test 20/20. Global dry-run ve deneme notu için iki yeni test var; ikisi de düzeltmeden önce kırılıyordu.
  - GUI Qt6 ile derlendi.
- **Ryzen:**
  - `cargo test` geçti (26 + 5).
  - GUI uyarısız derlendi. `-DRCO_BUILD_TESTS=ON` ile `ctest` 7/7.
  - `bash -n install.sh` tamam.
  - `DESTDIR` ile staged kurulum denendi: otomatik grup algılama, `--admin-group`, yükseltmede koruma, geçersiz ad reddi ve grup yokken uyarı (sahte `getent` ile).
  - Kural, node ile polkit taklit edilerek üç grup senaryosunda doğrulandı. Betik repoya eklenmedi.
  - Gerçek polkit, gerçek kurulum ve `health-reader` çalıştırılmadı.
- Qt6 (`qt6-base-dev`, `qt6-svg-dev`) yalnızca o oturumun konteynerine kuruldu. Yeni oturumda GUI derlemek için yeniden kurulmalı.
- Hiçbir şey gerçek CPU/GPU üzerinde denenmedi.

## Çalışma tercihlerim
- Varsayımları ve ödünleşimleri açıkça yaz. Belirsizlik varsa sor.
- En basit çözümü seç, istenmeyen özellik veya soyutlama ekleme.
- Yalnızca gereken satırlara dokun, mevcut stile uy. İlgisiz ölü kodu silme, bildir.
- Doğrulanabilir hedef koy, hatayı önce testle göster, sonra düzelt.

## Sıradaki iş
Bekleyen bir isteğim yok. Henüz yapılmamış tek iş donanım üzerinde doğrulama: CPU/GPU üzerinde ve gerçek polkit ile.
