# SüpürMac / SupurMac

**Türkçe** · [English](#english)

macOS için temizlik, uygulama kaldırma, disk analizi, sistem durumu ve bakım aracı.

**[⬇ Son sürümü indir](https://github.com/SonerOzturk/SupurMac-Releases/releases/latest)** · [Kaynak kod](https://github.com/SonerOzturk/SupurMac)

## Özellikler

- **Temizle:** Önbellekler, günlükler, geliştirici araçlarının artıkları (Xcode, Homebrew, npm, pip…), tarayıcı önbellekleri ve Çöp Sepeti. Proje derleme klasörlerini, simülatör sürümlerini, eski kurulum dosyalarını, silinmiş uygulama artıklarını ve sistem günlüklerini de bulur. Silinecek her dosyayı ağaç görünümünde gösterir.
- **Uygulamalar:** Uygulamayı ve tüm artıklarını (destek dosyaları, tercihler, kapsayıcılar, başlangıç öğeleri) birlikte kaldırır.
- **Analiz:** Diskte yer kaplayan klasörleri ve büyük dosyaları bulur.
- **Durum:** Sağlık puanı, işlemci (çekirdek başına), GPU, bellek, pil, disk, ağ ve sıcaklık kartları; tüm süreçlerin listesi, "Bu neden çalışıyor?" açıklaması, Sonlandır ve Zorla Çık.
- **Optimize:** DNS önbelleği, Spotlight dizini, bozuk tercih dosyaları, başlangıç öğeleri gibi bakım görevleri ve Dock, Finder gibi bileşenler için hızlı düzeltmeler.
- Türkçe ve İngilizce arayüz.

## Kurulum

1. `SupurMac-<sürüm>.dmg` dosyasını indirip açın.
2. **SupurMac**'i **Applications** klasörüne sürükleyin.

Uygulama Apple Developer ID ile imzalı ve Apple'ın noter onayından (notarization) geçmiştir; ilk açılışta uyarı çıkmaz.

**Gereksinimler:** macOS 14 Sonoma veya sonrası · Apple Silicon ya da Intel

## İzinler

- **Tam Disk Erişimi (isteğe bağlı):** Korumalı klasörlerdeki önbellekleri ve artıkları bulmak için. Sistem Ayarları → Gizlilik ve Güvenlik → Tam Disk Erişimi.
- **Yönetici yardımcısı (isteğe bağlı):** Ayarlar'dan kurulur. Root olarak çalışan süreçleri sonlandırmak ve yönetici gerektiren bakım görevlerini parola sormadan çalıştırmak için `/Library/PrivilegedHelperTools` altına yalnızca belirli komutları kabul eden küçük bir betik ve `/etc/sudoers.d` altına yalnızca bu betiğe izin veren tek satırlık bir kural ekler. Ayarlar'daki **Kaldır** düğmesi ikisini de siler.

## Gizlilik

SüpürMac internete bağlanmaz; veri toplamaz ve hiçbir yere göndermez. Silinen dosyalar varsayılan olarak Çöp Sepeti'ne taşınır; sistem verileri ve simülatör sürümleri ise kalıcı silinir (uygulama bunu önceden belirtir).

## Doğrulama

Her sürümün SHA-256 özeti sürüm notlarında yer alır:

```bash
shasum -a 256 SupurMac-<sürüm>.dmg
```

---

## English

A cleanup, uninstaller, disk analyzer, system status and maintenance tool for macOS.

**[⬇ Download the latest release](https://github.com/SonerOzturk/SupurMac-Releases/releases/latest)** · [Source code](https://github.com/SonerOzturk/SupurMac)

### Features

- **Clean:** caches, logs, developer tool leftovers (Xcode, Homebrew, npm, pip…), browser caches and the Trash. Also finds project build folders, simulator runtimes, old installers, leftovers of deleted apps and system logs, with a tree of every file to be removed.
- **Apps:** uninstalls an app together with all its leftovers.
- **Analyze:** finds the folders and large files taking up space.
- **Status:** health score, per-core CPU, GPU, memory, battery, disk, network and temperature cards; a full process list with "Why is this running?", Terminate and Force Quit.
- **Optimize:** maintenance tasks (DNS cache, Spotlight index, broken preferences, launch items) and quick fixes for Dock, Finder and more.
- Turkish and English interface.

### Install

Open the `.dmg` and drag **SupurMac** to **Applications**. Signed with Apple Developer ID and notarized by Apple.

**Requirements:** macOS 14 Sonoma or later · Apple Silicon or Intel

### Permissions

- **Full Disk Access (optional):** to find caches and leftovers in protected folders.
- **Admin helper (optional, installed from Settings):** a small script that accepts only specific commands, plus a one-line sudoers rule for it, to terminate root processes and run admin maintenance tasks without a password prompt. **Remove** in Settings deletes both.

### Privacy

SupurMac makes no network connections and collects no data. Deleted files go to the Trash by default; system data and simulator runtimes are deleted permanently (the app says so beforehand).
