# T3 Gemstone O1 için Pardus 25

Bu sayfa yapılan ve test edilen işlerin kısa özetidir. Ayrıntılar:
`docs/BELGE.md` (gerekçeler, sorunlar, ölçümler), `docs/PROSEDUR.md` (adım adım),
`docs/HDMI-YAMALARI.md` (çekirdek yamaları), `docs/SURUM-NOTLARI.md`,
`docs/SURUM-NOTLARI-2026.11-7.3.md` ve `docs/SURUM-NOTLARI-2026.11-6.12.md` (sürüm notları).

## 1. Ne üretiliyor

Çıktı bir ISO değil, SD karta doğrudan yazılan bir `.img.xz` dosyasıdır. İmajda iki bölüm vardır:
BOOT (128 MB FAT32) ve kök dosya sistemi (btrfs).

Açılış zinciri: ROM → `tiboot3.bin` (R5 SPL + TI firmware) → `tispl.bin` (TF-A, OP-TEE, A53 SPL)
→ `u-boot.img` → `Image` + DTB + initramfs → btrfs kök.

Bootloader (TF-A, OP-TEE, U-Boot), çekirdek ve initramfs kaynaktan, Pardus kurulumu paketlerden
üretilir; T3'ün hazır imajı kullanılmaz. Açılış zincirinde kaynağı kapalı olan yalnızca TI'ın
TIFS/DM ikilileridir.

Bütün imajlarda ortak: Pardus 25.2, Türkçe, kullanıcı `pardus` / `temppwd` (ilk girişte yeni şifre
istenir), sabit IP `10.42.0.12/24`, ilk açılışta kök bölümün SD kartın kalanına genişlemesi,
çekirdek güncelleme betiği.

## 2. Yayınlar

**Ana yayın** (`release/2026.11/`):

| İmaj | Ne | Çekirdek | Boyut | Kartta |
|---|---|---|---|---|
| `…-lite-<tarih>-own-klts-hdmi.img.xz` | Masaüstü: sade Pardus XFCE, HDMI, GPU (Vulkan) | 6.18 LTS + HDMI yamaları | 423 MB | HDMI görüntü, masaüstü; ses sürücüsü hatasız |
| `…-minimal-<tarih>-own-kmainline.img.xz` | Ekransız: SSH, ağ, kart araçları, Python 3 | 6.18 LTS, **yamasız** | 181 MB | 15 s açılış, 298 MB bellek, GPU, C7x |

Diğer yayınlar aynı Pardus kurulumunu ve aynı kart tanımını kullanır; yalnız çekirdek farklıdır:

- `release/2026.11-7.3/`: kernel.org 7.3.5 ile masaüstü ve ekransız imaj; ikisi de kartta açıldı.
- `release/2026.11-6.12/`: Pardus 25'in kendi çekirdeği Debian trixie 6.12.118 ile masaüstü ve
  ekransız imaj (BELGE §29).

Her imajın yanında `.sha256` bulunur; yayın klasöründe ayrıca `SHA256SUMS`, sürüm notu ve
`BUILDINFO.txt` (derlendiği git commit'i, sabit sürümler) yer alır.

## 3. Çekirdek seçenekleri (`--kernel`)

| Ad | Ne | Kullanım | Kartta |
|---|---|---|---|
| `lts-hdmi` | kernel.org 6.18 LTS + 20 HDMI yaması | masaüstü (varsayılan) | açıldı; HDMI, masaüstü, GPU |
| `mainline` | kernel.org 6.18 LTS, yamasız | ekransız (varsayılan) | açıldı |
| `stable-hdmi` | kernel.org 7.3.5 + 21 HDMI yaması | 7.3 yayınının masaüstü imajı | açıldı |
| `stable` | kernel.org 7.3.5, yamasız | 7.3 yayınının ekransız imajı | açıldı |
| `trixie-hdmi` | Debian trixie 6.12.118 + 6.18'den ekran/GPU sürücüleri + HDMI (14 yama) | Pardus 25 çekirdeğiyle masaüstü | açıldı; iki ayrı `lite` derlemesinde sorun görülmedi |
| `trixie` | Debian trixie 6.12.118, Debian'ın ayarı + kart parçaları | Pardus 25 çekirdeğiyle ekransız | denenmedi |
| `debian` | Debian 7.2.12 + 24 yama | önceki masaüstü çekirdeği; seçenek olarak duruyor | önceki masaüstü imajlarında kullanıldı |
| `t3` | T3'ün 6.12 çekirdeği | karşılaştırma için | — |

İki 6.18 çekirdeği aynı kaynaktan gelir ve **Aralık 2028'e kadar** güncellenebilir (kernel.org LTS).
7.3 çekirdekleri daha yeni ama LTS değil: 7.4 çıktıktan birkaç hafta sonra kapanır. `trixie`
çekirdekleri Debian'ın güvenlik güncellemelerini izler.

## 4. Yapılanlar

| Konu | Yapılan |
|---|---|
| Açılış zinciri | Bootloader ve initramfs kaynaktan üretiliyor. Pardus imajının açılmamasının nedeni BOOT bölümünün FAT düzeni ve `uEnv.txt` idi; bölüm T3 imajıyla aynı düzene getirildi (BELGE §12 #19, #20). Kök bölüm ilk açılışta kartın tamamına büyüyor |
| HDMI | Debian'ın hazır çekirdeğinde HDMI çalışmıyor (BELGE §20). Posta listesindeki `tidss` yamaları Debian 7.2, 6.18 LTS, 7.3 ve trixie 6.12 için ayrı ayrı uyarlandı. HDMI ses saati ve `playback-only` ayarı düzeltildi |
| GPU ve DSP | PowerVR GPU (Mesa 26, Vulkan) ve C7x DSP'ler çalışıyor. Masaüstü yavaşlığına yol açan `glamor` kapatıldı |
| Sistem boyutu | `full`, `lite` ve `minimal` seçenekleri. İmajlardan geliştirme araçları ve kullanılmayan firmware çıkarıldı (masaüstü 423 MB, ekransız 181 MB) |
| Depo düzeni | Tek komut (`build.sh`), tek kart tanımı (`board/dts/`), tek sürüm dosyası (`versions.env`), yayın betiği (`scripts/06`) |
| Kartta güncelleme | Yeni çekirdek, kart sökülmeden SSH ile kuruluyor (`scripts/05-kernel-deploy.sh`); eski çekirdeğe geri dönülebiliyor |
| Kurulum belgeleri | Temiz bir Pardus 25 makinesinde yapılan derlemede çıkan eksikler belgelere işlendi; betiklerin çalıştırma izni git'e kaydedildi |

**Depo** (git):

| Ne | Nerede |
|---|---|
| Tek komut | `build.sh` |
| Sabit sürümler (hepsi) | `versions.env` |
| Adım betikleri | `scripts/00`–`06` |
| Kart tanımı (tek kaynak) | `board/dts/` |
| Çekirdekler | `kernels/lts-hdmi/`, `kernels/stable-hdmi/` (yamalar), `kernels/mainline/` (ortak derleme betiği), `kernels/stable/`, `kernels/trixie/` (Debian 6.12 derleme betiği), `kernels/trixie-hdmi/` (yamalar), `kernels/debian/` |
| Kartta çalışan güncelleme betiği | `board/gemstone-kernel-update` |
| Belgeler | `README.md`, `docs/` |

## 5. Nasıl yeniden üretilir

Pardus 25 (x86_64) veya Debian 13 tabanlı bir dağıtımda (4 işlemci, 4–6 GB bellek, 60 GB disk),
normal kullanıcıyla:

```bash
# bir kez: bağımlılıklar (README "Hızlı başlangıç") ve depo; sudo kullanmadan
git clone https://github.com/mlozturk/pardus-t3-gemstone.git gemstone && cd gemstone

./build.sh desktop  --release 2026.11     # masaüstü imajı
./build.sh headless --release 2026.11     # ekransız imaj
sudo ./scripts/04-flash-sd.sh /dev/sdX release/2026.11/<imaj>.img.xz
```

`build.sh` kaynakları indirir (git kaynakları `versions.env`'deki commit'lere sabit; çekirdek
arşivlerinin SHA-256 özetleri denetlenir), bootloader'ı ve çekirdeği derler, kök dosya sistemini
kurup imajı üretir. Yalnız imaj adımı `sudo` ister. İlk tam derleme ~2 saat; sonraki imaj üretimi
~10–20 dakika (çekirdek yeniden derlenirse +10–11 dakika). Adım adım: `docs/PROSEDUR.md`.

**Yeniden üretilebilirlik:** HDMI yama serisi temiz bir 6.18.64 kaynağına baştan uygulandığında
çekirdeğin derlendiği ağacın dosya dosya aynısını veriyor; Debian serisi de temiz 7.2.12 kaynağına
uyuyor. Tek kaynaktan üretilen DTB'ler eskileriyle karşılaştırıldı: düğümler ve özellikler aynı,
yalnız `phandle` numaraları ve T3'ün zaman damgası farklı. Paketler Pardus/Debian depolarından
geldiği için farklı günlerde yapılan derlemelerde paket sürümleri (güvenlik güncellemeleri) farklı
olabilir; çekirdek, bootloader ve kart tanımı aynı kaynaklardan üretilir.

## 6. Açık konular

| Konu | Durum |
|---|---|
| Debian 6.12 (`trixie*`) | Masaüstü kartta açıldı, sorun görülmedi; GPU ve HDMI sesi ayrıca ölçülmedi, ekransız kartta denenmedi |
| HDMI sesi kulakla | Sürücü hatasız, 44,1 kHz; hoparlörlü ekranda dinlenmedi |
| Ekran karardıktan sonra görüntünün geri gelmemesi | Debian çekirdeğinde görüldü; 6.18'de denenmedi |
| Ethernet `rgmii-id` ayarı | Sürücü öneriyor, denenmedi (çalışan: `rgmii-rxid`) |
| HDMI yamalarının ana Linux'a girmesi | Bekleniyor; girince masaüstü de yamasız çekirdeğe geçer |
| Kamera / DSI ekran eklentileri | 6.18, 7.3 ve Debian çekirdeklerinde yok; yalnız T3 6.12'de var |
| `apt upgrade` ile çekirdek güncelleme | Ayrı bir apt deposu gerekli, kurulmadı; çekirdek şimdilik SSH ile güncelleniyor (`scripts/05-kernel-deploy.sh`) |
| C7x'te gerçek yapay zekâ firmware'i | Şu an TI'ın deneme firmware'i; TIDL/EdgeAI kitaplıkları yok |
| Masaüstüne tarayıcı | `lite`'ta bilerek yok; `full`'da Firefox var |
| Masaüstünün GPU ile çizilmesi | Bilerek kapalı (`glamor`); GPU yalnız Vulkan'a açık |

Derleme makinesindeki şifresiz `sudo` kuralı (`/etc/sudoers.d/gemstone-build`) iş bitince
kaldırılmalı: `sudo rm /etc/sudoers.d/gemstone-build`. Karttaki sınırlı kural imaja konmaz; yeni
kartta `scripts/05` öncesi bir kez elle eklenir (BELGE §22.3; güvenlik: §22.8).
