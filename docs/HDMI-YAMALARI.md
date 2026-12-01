# HDMI yamaları: Debian 7.2.12, 6.18 LTS, 7.3 ve Debian trixie 6.12

Kartın HDMI'ı işlemcinin (TI AM67A / J722S) görüntü birimine (DSS) bağlıdır. Kartta görüntü yolu
şöyledir:

```
AM67A: DSS1 ──DPI──> SiI9022 ──> HDMI soketi
                     ^
McASP1 ───I2S────────┘  (HDMI ses)
```

Kartta OLDI (LVDS) kullanılmaz; DSS1'in DPI çıkışı SiI9022'ye gider. Sürücü tarafında bu yol
`tidss` (DSS1/DPI), `sii902x` (SiI9022) ve `simple-audio-card` + `hdmi-codec` (McASP1) ile kurulur.

DSS sürücüsünün bu işlemciyi tanıması ana Linux'a **henüz girmedi**; destek, Tomi Valkeinen'in
(tidss sürücüsünün bakımcısı) yama serileriyle geliyor. Bu depoda aynı HDMI yamaları dört çekirdek
yapılandırmasına taşınır:

| Yapılandırma | Klasör | Kaynak | Yamalar | Sürüm |
|---|---|---|---|---|
| Debian 7.2.12 | `kernels/debian/` | Debian `linux 7.2.12-1~bpo13+1` (trixie-backports), Debian'ın kendi yamalarıyla | 24 yama: 22 HDMI + 2 GPU/VPU | `7.2.12-gemstone+` |
| 6.18 LTS | `kernels/lts-hdmi/` | kernel.org `linux-6.18.64.tar.xz` | 20 HDMI | `6.18.64-gemstone-hdmi+` |
| 7.3 | `kernels/stable-hdmi/` | kernel.org `linux-7.3.5.tar.xz` | 21 HDMI | `7.3.5-gemstone-stable-hdmi+` |
| trixie 6.12 | `kernels/trixie-hdmi/` | Debian `linux 6.12.118-1`, Debian'ın kendi yamalarıyla | 14: 6.18 sürücüleri + HDMI + 6.12 uyarlaması | `6.12.118-gemstone-trixie-hdmi+` |

Bütün yapılandırmalar kart tanımını `board/dts/` altından alır. HDMI'lı yapılandırmalar
`k3-am67a-t3-gem-o1-lts-hdmi.dts` kullanır; Debian 7.2.12 bunun yerine
`k3-am67a-t3-gem-o1.dts` kullanır. Ekransız `mainline`, `stable` ve `trixie` yapılandırmaları
`k3-am67a-t3-gem-o1-headless.dts` kullanır. GPU/VPU düğümleri Debian 7.2.12'de 0023–0024
yamalarıyla, diğer üç HDMI yapılandırmasında `k3-am67a-t3-gem-o1-gpu-v7.4.dtsi` ile gelir.

kernel.org'da 7.2 serisi kapandı; 6.18 LTS uzun destekli; 7.3 LTS değil; trixie 6.12 ise Debian
13'ün güvenlik güncellemeleri alan serisidir.

(§ numaraları `docs/BELGE.md`'ye göredir.)

## 1. Seriler ve kaynakları

| Seri | Yamalar | Posta listesi |
|---|---|---|
| Tomi Valkeinen, *arm64: ti: Use syscon for the main conf* | 6 | <https://lore.kernel.org/all/20260528-ti-main-conf-v1-0-a54ac5c8d081@ideasonboard.com/> |
| Tomi Valkeinen, *drm/tidss: Add BeagleY-AI display support (and some more)* **v3** | 15 (+1 parça) | <https://lore.kernel.org/all/20260529-beagley-ai-display-v3-0-7fefdc5d1adf@ideasonboard.com/> |

Bu belgede "ana Linux", kernel.org'un mainline ağacıdır; LTS dalları ayrıca belirtilir.

Ana Linux'taki durum: HDMI yamaları **kabul edilmedi**. Daha sonra 10 yamalık bir "hazırlık"
serisi gönderildi ve "kuyruğa alındı" belirtildi; hangi ağaca alındığı yazılmadı. Asıl HDMI
yamaları bekliyor. Gönderildikleri yer: DRM için `drm-misc-next` (DRM bakımcılarının next dalı),
kart tarifleri için TI K3 DTS bakımcılarının `ti-k3-dts-next` dalı. Bunlar ana Linux'a doğrudan
değil, ilgili bakım ağacı/SoC ağacı üzerinden girer. Yamaların yazarları: Tomi Valkeinen,
Swamil Jain (AM62P ekran birimi), Jayesh Choudhary (işlemci tarifine ekran birimi), Andrew Davis
(BeagleY-AI HDMI).

## 2. 7.2 serisinden 6.18 serisine taşıma

"Debian" sütunu `kernels/debian/patches/`, "6.18" sütunu `kernels/lts-hdmi/patches/` numarasıdır.

| Debian | 6.18 | Konu | 6.18'de |
|---|---|---|---|
| 0001 | 0001 | dts: j784s4/j742s2 `pcieN-ctrl` düğüm adları | olduğu gibi |
| 0002 | 0002 | dts: k3-am62*: `clock-controller` → `clock` | **uyarlandı** (a) |
| 0003 | — | dts: k3-am62-main: `oldi-io-controller` → `dss-oldi-io-ctrl` | **atlandı** (b) |
| 0004–0005 | 0003–0004 | bindings: `ti,j721e-system-controller` gevşetme + yeni uyumlular | olduğu gibi |
| 0006 | 0005 | dts: "main conf" bölgesi `syscon` + `simple-mfd` | olduğu gibi |
| 0007–0011 | 0006–0010 | bindings: DSS (AM62L'nin ayrılması, sadeleştirme, OLDI güç alanı, `ti,dpi-io-ctrl`, AM62P DSS) | olduğu gibi |
| 0012 | — | tidss: fazladan `pm_runtime_mark_last_busy` kaldırma | **atlandı** (c) |
| 0013 | 0011 | tidss/oldi: kullanılmayan `OLDI_LB_CTRL` tanımı | olduğu gibi |
| 0014 | 0012 | tidss: DPI çıkışını algılama | olduğu gibi |
| 0015 | 0013 | tidss: DPI veri/senkron kenar ayarı (`ti,dpi-io-ctrl`) | **uyarlandı** (d) |
| 0016 | 0014 | tidss: `DPIENABLE` biti | **uyarlandı** (d) |
| 0017 | 0015 | tidss/oldi: OLDI sinyal kutupları (v3 11/15'in uyan parçası) | olduğu gibi |
| 0018 | 0016 | tidss/oldi: OLDI'yi yardımcı (aux) sürücüye çevirme | olduğu gibi |
| 0019 | 0017 | tidss: AM62P ekran birimi desteği (`ti,am62p-dss`) | olduğu gibi |
| 0020 | 0018 | dts: k3-am62p-j722s-common-main: ekran birimi düğümleri | **uyarlandı** (e) |
| 0021 | 0019 | dts: BeagleY-AI HDMI görüntü ve ses | olduğu gibi |
| 0022 | 0020 | tidss/oldi: OLDI kutupları (v3 11/15'in kalan parçası, `atomic_check`) | **uyarlandı** (f) |
| 0023 | — | dts: GPU düğümü (ana Linux 7.4, `9c8d40bf`) | kart tarafında: `gpu-v7.4.dtsi` |
| 0024 | — | dts: VPU'ya SRAM (ana Linux 7.4, `330236fd`) | kart tarafında: `gpu-v7.4.dtsi` |

`0023` ve `0024` için verilen hash'ler ana Linux commit'leridir. Debian serisi
`--zero-commit` kullanılmadan üretildiği için bütün yama dosyalarının `From` satırlarında yerel
commit hash'leri bulunur (örneğin `0023`'te `41c517...`, `0024`'te `14dd...`); 0001–0022 bir
aralıktan, 0023–0024 ayrı bir aralıktan çıkarıldı. 6.18, 7.3 ve trixie serileri `--zero-commit`
ile üretildiği için onların `From` satırları sıfırdır.

v3 serisinin 11. yaması (OLDI kutupları) 7.2.12'ye uygulanırken tek parça uymamıştı; iki parçaya
bölündü (0017 + 0022). 6.18'de aynı bölünme korundu.

### Uyarlamalar ve atlananlar

Bu bölümdeki 6.18 uyarlamalarında yeni kod yazılmadı; 6.18 ile 7.2 arasında yeri değişen kod,
yamanın 6.18'deki karşılığına kondu. Her biri `git am` uygulamasında reddedilen parçaya (hunk)
bakılarak yapıldı.

Aşağıda her uyarlama ve atlanan yama, 7.2'deki ve 6.18'deki karşılığıyla verilmiştir.

**(a) 0002 — `clock-controller` adı**

- 7.2'de: AM62P'nin `audio_refclk0/1` düğümleri ortak dosyada
  (`k3-am62p-j722s-common-main.dtsi`).
- 6.18'de: Aynı düğümler `k3-am62p-main.dtsi`'de; J722S'inkiler (`k3-j722s-main.dtsi`) zaten
  `clock@` adlı.
- Yapılan: Ad değişikliği `k3-am62p-main.dtsi`'ye yapıldı. Bu kartın işlemcisi J722S olduğu için
  J722S dosyasında değişiklik gerekmedi.

**(b) 0003 — `oldi-io-controller` düğümü**

- 7.2'de: AM62'de `dss_oldi_io_ctrl: oldi-io-controller@8600` var.
- 6.18'de: Bu düğüm AM62 dosyasında yok.
- Yapılan: Atlandı. Yalnız AM62'yi ilgilendiriyor; bu kartın işlemcisi J722S olduğu için etkisi
  yok. Sonraki yamalar ona dayanmıyor.

**(c) 0012 — gereksiz `pm_runtime_mark_last_busy`**

- 7.2'de: `pm_runtime_put_autosuspend()` son kullanım zamanını kendisi işaretler; ayrı çağrı
  gereksiz.
- 6.18'de: `tidss_runtime_put()` içine `dev_dbg()` eklendiği için yama bağlamı değişmiş; ayrıca
  `pm_runtime_put_autosuspend()` burada da işaretlemeyi kendisi yapıyor.
- Yapılan: Atlandı. Yama alınmadığı için çağrı yerinde kalıyor; bu yalnızca gereksiz bir
  işaretleme, davranışı bozmuyor.

**(d) 0015, 0016 — DPI kutup/zamanlama ayarı**

- 7.2'de: Görüntü çıkışının kutup/zamanlama ayarı `dispc_vp_prepare()` içinde.
- 6.18'de: Aynı ayarlar `dispc_vp_enable()` içinde (7.x'te prepare'a taşınmış).
- Yapılan: İki ekleme (DPI saat yönü yazımı, `DPIENABLE` biti) `dispc_vp_enable()` içine,
  `DISPC_VP_SIZE_SCREEN` yazımından sonra ve birim açılmadan (`ENABLE` biti) önce kondu: 7.2'deki
  sırayla aynı.

**(e) 0020 — `dss_oldi_io_ctrl` düğümünün yeri**

- 7.2'de: Düğüm `main_conf` içinde `audio_refclk` düğümlerinin yanına ekleniyor.
- 6.18'de: Ortak dosyada `audio_refclk` düğümleri yok (bkz. a).
- Yapılan: Düğüm `main_conf` bölgesinin başına (`phy_gmii_sel`'den önce) eklendi; adres ve içerik
  aynı.

**(f) 0022 — OLDI `atomic_check` işlevi**

- 7.2'de: `tidss_oldi_atomic_check()` `pre_enable`'ın önüne; `pre_enable` imzası
  `struct drm_atomic_commit *`.
- 6.18'de: İmza `struct drm_atomic_state *` (7.x'te ad değişmiş).
- Yapılan: Fonksiyon aynı içerikle `tidss_oldi_atomic_pre_enable()`'ın önüne eklendi; işlev
  tablosuna `.atomic_check` kaydı yamanın uyan kısmından geldi.

6.18 kopyası `drm_atomic_state` imzasını kullanır. Trixie 0002–0013 aynı 6.18 gövdesiyle gelir;
0014 bunu 6.12'nin `drm_bridge_state` imzasına çevirir. 7.3 ve Debian kopyaları
`drm_atomic_commit` imzasını kullanır.

**Yama serisinin temizliği:** Debian 7.2 ve 6.18 serilerinde OLDI kutup yamasının ilk parçası
(Debian 0017 / 6.18 0015) gereksiz bir `tidss_oldi.c.rej` dosyası (reddedilmiş parça kaydı)
ekliyordu; ikinci parçası (0022 / 0020) onu siliyordu. Bu dosya son haliyle yamalarda yok.
Ardından iki seri temiz kaynağa baştan uygulandı: 6.18 serisi çekirdeğin derlendiği ağacın dosya
dosya aynısını verdi; Debian serisi yalnız kart tanımı dosyaları (`board/dts/` altına taşınan üç
dosya) dışında aynı sonucu verdi.

## 3. Kart tanımında HDMI ses düzeltmeleri

HDMI ses kartı tanımı `board/dts/k3-am67a-t3-gem-o1-display.dtsi` içindedir; dört HDMI
yapılandırması da bu dosyayı kullanır. 6.18 yapılandırmasında iki sorun görüldü (BELGE §27.4) ve
düzeltmeler kart tanımına yapıldı:

### Ses hızı

**Belirti:** Ses ~%8 yavaş ve kalın; Debian 7.2'de de "Sample-rate is off by … PPM" olarak
görülüyordu.

**Neden:** `&mcasp1 { auxclk-fs-ratio = <2177>; }` (T3 ve BeagleY-AI'den gelen) sürücüye "AUXCLK =
2177 × örnekleme hızı" diyor. Gerçek AUXCLK sabit 96 MHz; oran yalnız 44,1 kHz'te doğru. PipeWire'ın
48 kHz'inde sürücü 104,5 MHz sanıp yanlış bölen seçiyordu.

**Düzeltme:** Oran kaldırıldı; ses kartının işlemci (`cpu`) düğümüne `system-clock-frequency =
<96000000>` eklendi. Sürücü her hızın gerçek hatasını hesaplayıp yalnız 44,1 kHz ailesini sunuyor;
PipeWire dönüştürüyor. Kartta: "off by 400 PPM" (%0,04).

### Kayıt denemesi

**Belirti:** "stream has more channels (2) than are enabled in mcasp (0)", ASoC error -22 (sürekli).

**Neden:** Ses sunucusu HDMI'dan kayıt açmayı deniyor; McASP1'de giriş hattı yok. Kart düzeyindeki
`playback-only` 6.12 ve 6.18'de etkisiz: `graph_util_parse_link_direction()` bayrağı kart, `cpu` ve
`codec` düğümünden sırayla okuyup her seferinde üstüne yazıyor (7.x'te "yalnız varsa yaz" diye
düzeltilmiş).

**Düzeltme:** `playback-only` `cpu` ve `codec` düğümlerine de eklendi. 6.12 ve 6.18'de aynı sonucu
verir; 7.x'te kart düzeyindeki bayrak yeterli olur.

Düzeltmelerin ikisi de `board/dts/k3-am67a-t3-gem-o1-display.dtsi` içindedir; Debian 7.2.12, 6.18,
7.3 ve trixie 6.12 aynı dosyayı kullanır.

## 4. Ayar (config) farkı

Debian 7.2.12 ve 6.18 LTS arasındaki temel farklar aşağıdadır; 7.3, 6.18'in ayarını; trixie 6.12,
Debian'ın 6.12 ayarını izler.

| | Debian 7.2.12 | 6.18 LTS |
|---|---|---|
| Başlangıç | Debian'ın arm64 ayarı (`linux-base-7.2.12+deb13-arm64` paketinden) | `make defconfig` |
| Diğer işlemci aileleri | açık (Debian her kartı destekler) | kapalı (yalnız `ARCH_K3`) |
| Ekran / HDMI / ses | `DRM_TIDSS`, `DRM_SII902X`, McASP, simple-card, hdmi-codec: modül | aynısı, modül (§27.3) |
| GPU | `DRM_POWERVR` (Debian ayarında kapalı; burada modül) | `DRM_POWERVR` (modül) |
| Modül imzası | açık, anahtar derlemede üretilir | kapalı (`defconfig`); imza denetimi de kapalı olduğu için imzasız modüller çekirdeği kirli işaretlemez |
| SA2UL kripto hızlandırıcı | kapalı (Debian 7.2'de kripto öz testlerinde çöküyordu, §21.3) | açık (modül, `defconfig`'teki gibi); bilinen bir çökme yok |
| Hata ayıklama bilgisi | kapalı | kapalı |

Ses tarafında dört yapılandırmada da `SND_SOC_DAVINCI_MCASP`, `SND_SOC_TI_UDMA_PCM`,
`SND_SOC_TI_EDMA_PCM`, `SND_SOC_TI_SDMA_PCM`, `SND_SIMPLE_CARD` ve `SND_SOC_HDMI_CODEC` açıktır;
`TI_SYSCON_CLK` ve `TI_K3_UDMA` da açıktır. Ses sorunlarının ikisi de ayardan değil, kart
tanımından ve eski ASoC ayrıştırıcısından (6.12/6.18) kaynaklanıyordu.

`Image`, modül ve initramfs boyutları ayar ve paket sürümüne göre değişir; örnek ölçümler
`docs/BELGE.md` §24.2 ve §27.3'tedir.

## 5. 6.18.y sürümüne geçiş

LTS serisine yalnızca hata düzeltmeleri girer; ekran sürücüsü (`drivers/gpu/drm/tidss/`) genelde
değişmez, yamalar uymaya devam eder. `versions.env` içindeki `MAINLINE_VERSION` değişince
`kernels/lts-hdmi/build.sh` kaynağı yeniden açar ve 20 yamayı uygular; uymayan olursa `git am`
orada durur. Bu durumda:

```bash
cd kernels/lts-hdmi/src             # yarım kalmış git am
git am --show-current-patch=diff    # uymayan parça
# uymayan parça elle yerleştirilir, sonra:
git add -A && git am --continue
git format-patch --filename-max-length=40 --zero-commit -o ../patches v6.18.65..HEAD
```

Buradaki `v6.18.65` yalnızca örnektir; etiketi `kernels/mainline/build.sh` yeni sürümde
`git tag "v$V"` ile `v6.18.<YENİ>` olarak koyar. Yeni yama seti
`kernels/lts-hdmi/patches/` altına yazıldıktan sonra `kernels/lts-hdmi/build.sh` yeniden
çalıştırılır; damga dosyası yama özetini içerdiği için kaynak yeniden hazırlanır. Aynı yöntem
`kernels/stable-hdmi` (etiket `v7.3.<YENİ>`, yine `kernels/mainline/build.sh`) ve
`kernels/trixie-hdmi` (etiket `debian-<Debian sürümü>`, `kernels/trixie/build.sh` koyar) için de
geçerlidir.

Bu komutlar Pardus 25 (x86_64) üzerinde çalıştırılır; Debian 13 tabanlı dağıtımlarda aynı araçlar
bulunur. Birebir aynı çıktı için `versions.env` içindeki sürümlerin de aynı olması gerekir.

## 6. 7.3 serisi (`kernels/stable-hdmi/`)

Aynı yamalar kernel.org **7.3.5**'e de taşındı (`kernels/stable-hdmi/patches/`, 21 yama). Derleme
`kernels/stable-hdmi/build.sh` ile yapılır; bu betik `TRACK=stable VARIANT=hdmi
kernels/mainline/build.sh` çalıştırır. 7.3, 7.2'ye çok yakın olduğu için 6.18 için yapılan
uyarlamaların (Debian numaralarıyla 0002, 0015, 0016, 0020, 0022) hiçbiri gerekmedi; buna karşılık
0014 7.3'te uyarlandı. Debian serisiyle farkı:

| Debian | 7.3 | Durum |
|---|---|---|
| 0001–0013 | 0001–0013 | olduğu gibi (0012 `pm_runtime_mark_last_busy` silme dahil: 7.3'te de geçerli) |
| 0014 | 0014 | **uyarlandı:** `tidss_kms.c`'deki köprü arama bloğu 7.3'te değişmiş; `dpi_output` ataması `dev_err_probe` bloğundan sonra, `if (panel) {` satırından önce |
| 0015–0020 | 0015–0020 | olduğu gibi |
| 0021 | — | **atlandı:** BeagleY-AI kart tarifi; kısmen 7.3'te var, bu kartın tarifi değil |
| 0022 | 0021 | olduğu gibi |
| 0023–0024 | — | GPU/VPU-SRAM, 6.18'deki gibi `board/dts/k3-am67a-t3-gem-o1-gpu-v7.4.dtsi`'den |

Kart tanımı 6.18 HDMI çekirdeğiyle aynı dosyadır (`k3-am67a-t3-gem-o1-lts-hdmi.dts`); ayar da
aynıdır (`defconfig` + TI K3 + ekran/ses). Sürüm adı `7.3.5-gemstone-stable-hdmi+`. 7.3 LTS
olmadığından 7.4 çıktıktan birkaç hafta sonra kapanır; uzun süreli kurulum için 6.18 LTS önerilir.

## 7. Debian trixie 6.12 (`kernels/trixie-hdmi/`)

Pardus 25'in kullandığı çekirdek Debian trixie'nin 6.12 serisidir; bu depoda `linux 6.12.118-1`
sabitlenmiştir. 6.12'de `tidss` sürücüsü `ti,am62p-dss` uyumlusunu, `imagination` sürücüsü de
PowerVR BXS-4-64'ü tanımıyor. HDMI serisi de 6.18 sürücülerine göre yazıldığı için 7.3'teki gibi
yalnız yamaları taşımak yetmedi; 14 yamalık seri
([patches/README](../kernels/trixie-hdmi/patches/README.md)):

| trixie | Ne | 6.18 serisiyle ilişkisi |
|---|---|---|
| 0001 | `drivers/gpu/drm/tidss` ve `drivers/gpu/drm/imagination` sürücüleri v6.18.64'ten; `include/uapi/drm/pvr_drm.h` 6.12'dekiyle aynı olduğu için yamada yer almaz | yeni |
| 0002–0013 | 6.18 serisinin 0001, 0005, 0009, 0011–0018, 0020'si | olduğu gibi |
| — | 6.18'in 0002–0004, 0006–0008, 0010, 0019'u | **atlandı:** başka kartların tarifleri ve `Documentation/devicetree/bindings`; 6.12'de o dosyalar farklı, bu karta etkisi yok |
| 0014 | 6.12 uyarlaması (9 dosya, 71 ekleme / 49 silme) | yeni |

Trixie 0002 ve 0004 de başka dosyalara dokunur: 0002 (6.18 serisinin 0001'i) j784s4 PCIe düğüm
adlarını düzeltir, 0004 (6.18 serisinin 0009'u) ise `ti,dpi-io-ctrl` özelliğinin binding'idir.
0002 6.12'ye temiz uyduğu ve 6.18 serisinin sırasını koruduğu için, 0004 ise 6.18 DTS'inin
kullandığı `ti,dpi-io-ctrl` özelliğini belgelediği için tutuldu. İkisinin de bu kartın DTB'sine
doğrudan etkisi yoktur.

0014'ün içeriği:

- köprü `attach()` ve OLDI `atomic_pre_enable/post_disable` imzaları 6.12'ninki;
- `devm_drm_bridge_alloc()` ve `auxiliary_device_destroy()` yerine eşdeğerleri
  (`tidss_compat612.h`);
- fbdev için `drm_fbdev_dma_setup()`;
- kip değiştirme sırası 6.12'nin standart yardımcıları (bu kartta HDMI DPI çıkışından, OLDI
  kullanılmıyor);
- GPU'da `drm_gem_shmem_vmap`, `drm_sched_start(s)`, `DRM_GPU_SCHED_STAT_NOMINAL`, eski
  `drm_gpuvm_sm_map()` imzası ve sürücü içinde `drm_sched_job_has_dependency()`.

Kart tanımı ve ses düzeltmeleri 6.18'dekiyle aynı dosyadır (`k3-am67a-t3-gem-o1-lts-hdmi.dts`).
Debian'ın 6.12 ayarında `DRM_TIDSS`, `DRM_SII902X`, `DRM_DISPLAY_CONNECTOR`, `SND_SIMPLE_CARD` ve
`SND_SOC_HDMI_CODEC` zaten açıktır. HDMI betiği bunlara ek olarak `DRM_POWERVR`,
`PHY_CADENCE_DPHY`, `SND_SOC_DAVINCI_MCASP`, `SND_SOC_TI_UDMA_PCM`, `SND_SOC_TI_EDMA_PCM` ve
`SND_SOC_TI_SDMA_PCM` seçeneklerini açar. Sürüm adı `6.12.118-gemstone-trixie-hdmi+`. Masaüstü
yapılandırması kartta açıldı; GPU (Vulkan) ve HDMI sesi ayrıca ölçülmedi.

## 8. HDMI yamaları ana Linux'a girdiğinde

HDMI yamaları ana Linux'a girip bir çekirdek sürümünde yayımlandığında, o sürümü kullanan
yapılandırmada ilgili yama serisi gereksizleşir. Örneğin yamalar 7.5 veya sonrasında
yayımlandığında yeni `mainline`/LTS çekirdeği yamasız kullanılabilir; 6.18 LTS kullanan
`lts-hdmi`, yamalar 6.18 serisine gelmedikçe yamalı kalır. 7.4 LTS olsa bile HDMI yamaları 7.4'e
girmediği için 7.4 tabanlı bir yapılandırma yamasız çalışmaz; yamalar bir sonraki LTS'e girene
kadar yama serisi gerekir. O sürümde:

- yamasız `mainline`/yeni LTS çekirdeği kullanılır;
- kart tanımına ekran dosyası (`k3-am67a-t3-gem-o1-display.dtsi`) eklenir ve `DRM_TIDSS`,
  `DRM_SII902X`, ses seçenekleri açılır;
- GPU/VPU düğümleri 7.4 ile ana Linux'a girdiği için `k3-am67a-t3-gem-o1-gpu-v7.4.dtsi`
  kaldırılabilir.

Debian'ın hazır çekirdeğine geçiş ise ancak HDMI yamaları Debian'ın kullandığı sürüme girdiğinde
mümkün olur; o noktada `debian` ve `trixie-hdmi` yamaları da gerekmez ve güncellemeler `apt` ile
gelir.

Takip: <https://lore.kernel.org/dri-devel/?q=am62p+dss>.
