# T3 Gemstone O1 için Pardus 25

Bu sayfa projenin kısa özetidir: elimizde ne var, ne yaptık, nasıl yeniden üretiriz. Ayrıntılar:
`docs/BELGE.md` (gerekçeler, sorunlar, ölçümler), `docs/PROSEDUR.md` (adım adım),
`docs/HDMI-YAMALARI.md` (çekirdek yamaları), `docs/SURUM-NOTLARI.md`,
`docs/SURUM-NOTLARI-2026.11-7.3.md` ve `docs/SURUM-NOTLARI-2026.11-6.12.md` (sürüm notları).

## 1. Elimizde ne var

**Ana yayın** (`release/2026.11/`) iki imajdan oluşur; imajlar SD karta doğrudan yazılır

| İmaj | Ne | Çekirdek | Boyut | Kartta |
|---|---|---|---|---|
| `…-lite-20261122-own-klts-hdmi.img.xz` | Masaüstü: sade Pardus XFCE, HDMI, GPU (Vulkan) | 6.18 LTS + HDMI yamaları | 423 MB | HDMI görüntü, masaüstü; ses sürücüsü hatasız |
| `…-minimal-20261122-own-kmainline.img.xz` | Ekransız: SSH, ağ, kart araçları, Python 3 | 6.18 LTS, **yamasız** | 181 MB | 15 s açılış, 298 MB bellek, GPU, C7x |

Her imajın yanında `.sha256` dosyası bulunur; yayın klasöründe ayrıca `SHA256SUMS`, sürüm notu ve
`BUILDINFO.txt` (derlendiği git commit'i, sabit sürümler) yer alır. İkisinde de: Pardus 25.2,
Türkçe, kullanıcı `pardus` / `temppwd` (ilk girişte yeni şifre istenir), sabit IP `10.42.0.12/24`,
ilk açılışta kök bölümün SD kartın kalanına genişlemesi, çekirdek güncelleme betiği.

Açılış zinciri: ROM → `tiboot3.bin` (R5 SPL + TI firmware) → `tispl.bin` (TF-A, OP-TEE, A53 SPL)
→ `u-boot.img` → `Image` + DTB + initramfs → btrfs kök. BOOT bölümü 128 MB FAT32'dir.

**Açılış zincirini kendimiz derliyoruz:** bootloader (TF-A, OP-TEE, U-Boot), çekirdek, initramfs
ve Pardus kurulumu. T3'ün hazır imajına bağlı değiliz; açılış zincirinde kapalı olan yalnızca
TI'ın TIFS/DM ikilileri (kaynak kodu yayımlanmıyor).

**Çekirdek seçenekleri** (`--kernel`):

| Ad | Ne | Kullanım |
|---|---|---|
| `lts-hdmi` | kernel.org 6.18 LTS + 20 HDMI yaması | masaüstü (varsayılan) |
| `mainline` | kernel.org 6.18 LTS, yamasız | ekransız |
| `stable-hdmi` | kernel.org 7.3.5 + 21 HDMI yaması | 7.3 yayınının masaüstü imajı |
| `stable` | kernel.org 7.3.5, yamasız | 7.3 yayınının ekransız imajı |
| `trixie-hdmi` | Debian trixie 6.12.118 (Pardus 25'in çekirdeği) + 6.18'den ekran/GPU sürücüleri + HDMI (14 yama) | masaüstü; kartta açıldı (25 Kas) |
| `trixie` | Debian trixie 6.12.118, Debian'ın ayarı + kart parçaları | ekransız; kartta denenmedi |
| `debian` | Debian 7.2.12 + 24 yama | eski masaüstü çekirdeği; seçenek olarak duruyor |
| `t3` | T3'ün 6.12'si | karşılaştırma için |

İki 6.18 çekirdeği aynı kaynaktan gelir ve **Aralık 2028'e kadar** güncellenebilir (kernel.org LTS).
7.3 çekirdekleri daha yeni ama LTS değil: 7.4 çıktıktan birkaç hafta sonra kapanır. Onlarla ikinci
bir yayın var: `release/2026.11-7.3/` (aynı Pardus, aynı kart tanımı, yalnız çekirdek farklı);
iki imaj da kartta açıldı. `trixie` çekirdekleri Pardus/Debian'ın kendi 6.12'si; Debian güvenlik
güncellemelerini izler
(BELGE §29). Onlarla üçüncü yayın: `release/2026.11-6.12/`.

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

## 2. Ne yaptık (kronoloji)

| Tarih | İş |
|---|---|
| 5–8 Kas | Derleme ortamı; bootloader ve T3 çekirdeği kaynaktan. Pardus 25 imajı açılmadı → neden: BOOT bölümünün FAT düzeni ve `uEnv.txt` (BELGE §12 #19, #20) |
| 15 Kas | Kendi bootloader'ımız ve initramfs'imizle açılış; ilk açılışta genişleme. Sade masaüstü (`lite`) |
| 16–17 Kas | Debian'ın hazır çekirdeğinde HDMI yok (§20) → Debian kaynağı + posta listesindeki HDMI yamaları; dmesg temizliği; SSH ile çekirdek güncelleme |
| 18 Kas | GPU (PowerVR, Mesa 26, Vulkan) ve C7x DSP'ler; masaüstü yavaşlığı (glamor) çözüldü |
| 21 Kas | Yamasız mainline çekirdek ve masaüstüsüz `minimal` sistem |
| 22 Kas | Betiklerin düzenlenmesi: tek komut, tek kart tanımı, tek sürüm dosyası, yayın betiği; eski imajlar temizlendi (21 GB) |
| 22 Kas | Ekransız çekirdek uzun destekli 6.18 LTS'e geçti (kartta açıldı) |
| 22 Kas | HDMI yamaları 6.18'e taşındı; masaüstü de 6.18 LTS'te (kartta HDMI çalıştı) |
| 22 Kas | İmajlardan geliştirme araçları ve kullanılmayan firmware çıkarıldı (masaüstü 423 MB, ekransız 181 MB); HDMI ses saati ve `playback-only` düzeltildi |
| 22 Kas | İkinci yayın: 7.3.5 çekirdekli masaüstü ve ekransız imaj (HDMI yamaları 7.3'e taşındı, 21 yama) |
| 24–25 Kas | Pardus 25'in kendi çekirdeği: Debian trixie 6.12.118 kaynağı ve ayarı; ekran/GPU sürücüleri 6.18'den taşındı. Masaüstü kartta açıldı |

## 3. Nasıl yeniden üretilir

Pardus 25 (x86_64) veya Debian 13 tabanlı bir dağıtımda (4 işlemci, 4–6 GB bellek, 60 GB disk),
normal kullanıcıyla:

```bash
# bir kez: bağımlılıklar (README "Gereksinimler") ve depo
git clone https://github.com/mlozturk/pardus-t3-gemstone.git gemstone && cd gemstone

./build.sh desktop  --release 2026.11     # masaüstü imajı
./build.sh headless --release 2026.11     # ekransız imaj
sudo ./scripts/04-flash-sd.sh /dev/sdX release/2026.11/<imaj>.img.xz
```

`build.sh` kaynakları indirir (git kaynakları `versions.env`'deki commit'lere sabit; çekirdek
arşivlerinin SHA-256 özetleri denetlenir), bootloader'ı ve çekirdeği derler, kök dosya sistemini
kurup imajı üretir. Yalnız imaj adımı `sudo` ister. İlk tam derleme ~2 saat; sonraki imaj üretimi
~10–20 dakika (çekirdek yeniden derlenirse +10–11 dakika). Adım adım: `docs/PROSEDUR.md`.

**Yeniden üretilebilirlik denetimi (22 Kasım):** HDMI yama serisi temiz bir 6.18.64 kaynağına
baştan uygulandı; çekirdeğin derlendiği ağacın dosya dosya aynısını verdi. Debian serisi de temiz
7.2.12 kaynağına uygulandı. Debian ve mainline için üretilen iki DTB, yeni tek kaynaktan üretilip
eskileriyle karşılaştırıldı; düğümler ve özellikler aynı, yalnız `phandle` numaraları ve T3'ün zaman
damgası farklı. Paketler Pardus/Debian depolarından geldiği için aynı gün olmayan bir derlemede
paket sürümleri (güvenlik güncellemeleri) farklı olabilir; çekirdek, bootloader ve kart tanımı aynı
kaynaklardan üretilir.

## 4. Açık konular

| Konu | Durum |
|---|---|
| Debian 6.12 (`trixie*`) | Masaüstü kartta açıldı, ilk bakışta sorunsuz; GPU ve HDMI sesi ayrıca ölçülmedi, ekransız kartta denenmedi |
| HDMI sesi kulakla | Sürücü hatasız, 44,1 kHz; hoparlörlü ekranda dinlenmedi |
| Ekran karardıktan sonra görüntünün geri gelmemesi | Debian çekirdeğinde görüldü; 6.18'de denenmedi |
| Ethernet `rgmii-id` ayarı | Sürücü öneriyor, denenmedi (çalışan: `rgmii-rxid`) |
| HDMI yamalarının ana Linux'a girmesi | Bekleniyor; girince masaüstü de yamasız çekirdeğe geçer |
| Kamera / DSI ekran eklentileri | 6.18, 7.3 ve Debian çekirdeklerinde yok; yalnız T3 6.12'de var |
| `apt upgrade` ile çekirdek güncelleme | Kendi apt depomuz gerekli; kurulmadı (şimdilik SSH ile `scripts/05-kernel-deploy.sh`) |
| C7x'te gerçek yapay zekâ firmware'i | Şu an TI'ın deneme firmware'i; TIDL/EdgeAI kitaplıkları yok |
| Masaüstüne tarayıcı | `lite`'ta bilerek yok; `full`'da Firefox var |
| Masaüstünün GPU ile çizilmesi | Bilerek kapalı (`glamor`); GPU yalnız Vulkan'a açık |

Derleme makinesindeki şifresiz `sudo` kuralı (`/etc/sudoers.d/gemstone-build`) iş bitince
kaldırılmalı: `sudo rm /etc/sudoers.d/gemstone-build`. Karttaki sınırlı kural imaja konmaz; yeni
kartta `scripts/05` öncesi bir kez elle eklenir (BELGE §22.3; güvenlik: §22.8).
