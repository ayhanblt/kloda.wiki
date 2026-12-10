<p align="center">
  <img src="https://kloda.app/kloda-logo-512.png" alt="Kloda Logo" width="72" height="72" />
</p>

<h1 align="center">Kloda Dokümantasyonu</h1>

<p align="center">
  <strong>Android, iOS, macOS ve Windows 11 için yerel öncelikli, uçtan uca şifreli ve açık kaynaklı fotoğraf/dosya yedekleme platformu.</strong><br/>
  Sürüm: <code>V1 (1.0.0)</code> · Lisans: <code>GNU AGPL-3.0</code> · Web: <a href="https://kloda.app/docs/">kloda.app/docs</a>
</p>

> [!NOTE]
> Medyalarınız ve belgeleriniz, dosyalarınızı veya anahtarlarınızı saklayan merkezi bir sunucu olmaksızın cihazlarınız ile kendi depolama hedefleriniz arasında doğrudan aktarılır.

---

## 1. Mimari ve Güvenlik Modeli

Kloda; merkezi dosya sunucusu, kullanıcı veritabanı veya OAuth belirteç aracısı barındırmayan **sıfır-merkezi-sunucu** mimarisi üzerine kuruludur. Kişisel fotoğraflarınız, videolarınız, hedef parolalarınız ve eşleştirme anahtarlarınız geliştirici sunucularına hiçbir zaman gönderilmez.

### Doğrudan PC Eşleştirme: Yerel Ağ (LAN) ve İsteğe Bağlı Uzaktan Erişim

Mobil ve Masaüstü uygulamaları güven ilişkisini QR kod eşleştirmesi ve **SPKI sabitlenmiş (SPKI-pinned) TLS 1.3 mTLS** (`packages/pairing-native`) üzerinden kurar.

```mermaid
flowchart LR
  subgraph LAN["Yerel Ağ Modu (LAN Öncelikli — Varsayılan)"]
    M1["Kloda Mobil"] -->|"Doğrudan SPKI-pinned TLS 1.3 mTLS"| R1["Yerel Wi-Fi / Router"]
    R1 -->|"İnternet kullanılmaz"| D1["Kloda Masaüstü"]
  end

  subgraph REMOTE["Uzaktan PC Erişimi (İsteğe Bağlı)"]
    M2["Kloda Mobil"] -->|"Şifreli WebRTC DataChannel + TLS 1.3 mTLS"| CF["Cloudflare Sinyalleşme / TURN"]
    CF -->|"Aracı düğüm içeriği göremez"| D2["Kloda Masaüstü"]
  end
```

<details open>
<summary><strong>Yerel Ağ (LAN Öncelikli) Detayları</strong></summary>

- Telefon ve bilgisayar aynı Wi-Fi/yerel ağdaysa tüm medya ve dosyalar doğrudan LAN üzerinden aktarılır.
- QR kod ile kurulan karşılıklı sertifika doğrulaması (**mTLS**) sayesinde ağdaki üçüncü taraflar trafiği okuyamaz.
- `Ayarlar → Uzaktan PC Erişimi` kapatıldığında Kloda yalnızca yerel ağda çalışır ve Cloudflare’e hiçbir istek göndermez.

</details>

<details>
<summary><strong>Uzaktan PC Erişimi (İsteğe Bağlı — Cloudflare TURN) Detayları</strong></summary>

- Eşleşmiş cihaz anahtarınızla şifrelenen geçici oturum verisi Cloudflare sinyalleşme üzerinden değiş tokuş edilir.
- Doğrudan P2P geçişi kurulamazsa aktarım Cloudflare TURN üzerinden yine uçtan uca şifreli (**WebRTC DataChannel + rustls TLS 1.3 mTLS**) olarak iletilir; röle düğümü dosya içeriğini göremez.
- İstediğiniz zaman `Ayarlar → Uzaktan PC Erişimi` bölümünden kapatarak katı **LAN-Only** moduna dönebilirsiniz.

</details>

### İnsan Tarafından Okunabilir Masaüstü Yedek Yapısı

Kloda dosyalarınızı kapalı bir arşiv formatına hapsetmez. Gelen aktarımlar önce atomik olarak hazırlanır, ardından Finder veya Dosya Gezgini ile doğrudan açabileceğiniz klasörlere yayınlanır:

```text
<YedekKökü>/
└── <Cihaz>/
    ├── .kloda/
    │   ├── staging/    # 1. Atomik hazırlama (yarıda kesilmelere karşı koruma)
    │   └── objects/    # 2. Sabit bağlantı (hardlink) ile tekilleştirme
    ├── Photos/         # 3. Doğrudan açılabilir fotoğraf klasörü
    └── Files/          # 3. Doğrudan açılabilir dosya klasörü
```

> [!IMPORTANT]
> **Üzerine yazma koruması:** Aynı isimde mevcut bir dosya varsa Kloda eski dosyanın üzerine asla yazmaz; yeni dosyayı otomatik olarak `ad (2).uzantı` biçiminde numaralandırır.

### İşletim Sistemi Destekli Anahtar Saklama

| Platform | Güvenli Kasa | Koruma Detayı |
| :--- | :--- | :--- |
| **Android** | Android Keystore | `noBackupFilesDir` ile bulut yedeği dışında güvenli saklama |
| **iOS** | Apple Keychain | Secure Enclave destekli cihaz içi anahtar koruması |
| **macOS** | macOS Keychain | Sistem anahtar zincirinde yerel eşleştirme ve kimlik kasası |
| **Windows 11** | Windows TPM / CNG | Donanım destekli kriptografik anahtar depolama |

---

## 2. Kurulum

Resmi masaüstü sürümleri (**Mac App Store**, **Microsoft Store** ve doğrudan imzalı kurucular) ücretsizdir; hiçbir reklam SDK'sı, analitik veya üçüncü taraf izleme aracı içermez.

<details open>
<summary><strong>macOS (Apple Silicon — macOS 13 Ventura ve üzeri)</strong></summary>

1. **Mac App Store veya DMG ile kurun:** Kloda’yı Mac App Store üzerinden tek tıkla yükleyin ya da [Kloda-1.0.0-macos-arm64.dmg](https://github.com/ayhanblt/kloda/releases/download/v1.0.0/Kloda-1.0.0-macos-arm64.dmg) dosyasını indirip `Kloda.app` simgesini `Applications` klasörüne sürükleyin.
2. **Kloda’yı başlatın:** Uygulamalar (`Applications`) veya Launchpad üzerinden açın.
3. **Oturum açılışında başlatma (İsteğe bağlı):** Mac’inizin arka planda yedek almaya hazır kalması için Ayarlar altından *"Oturum açılışında Kloda’yı başlat"* seçeneğini açın.

**SHA-256 Doğrulama (Terminal):**
```bash
shasum -a 256 ~/Downloads/Kloda-1.0.0-macos-arm64.dmg
# Beklenen (v1.0.0): 493f8b8fe74462ecb6cd24acb1237a9bcd12f068238f758f26b430029f88ba08
```

> [!TIP]
> Pencereyi kapattığınızda alıcı servisi macOS menü çubuğunda (menu bar tray) sessizce çalışmaya devam eder.

</details>

<details>
<summary><strong>Windows 11 (64-bit — TPM 2.0)</strong></summary>

1. **Microsoft Store veya kurulum sihirbazı ile yükleyin:** Kloda’yı Microsoft Store üzerinden tek tıkla kurun ya da [Kloda-1.0.0-windows-x64-setup.exe](https://github.com/ayhanblt/kloda/releases/download/v1.0.0/Kloda-1.0.0-windows-x64-setup.exe) kurucusunu çalıştırıp Kullanım Koşulları ile Lisans metnini onaylayın.
2. **Kurulumu tamamlayın:** Doğrudan kurucuda masaüstü kısayolu tercihini seçip kurulumu bitirin.
3. **Kloda’yı başlatın:** Başlat Menüsü veya masaüstü kısayolundan açın.

**SHA-256 Doğrulama (PowerShell):**
```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Kloda-1.0.0-windows-x64-setup.exe" -Algorithm SHA256
# Beklenen (v1.0.0): d4717e17cb6371cfb26c36fa4e59812df2d14819fe40b0eed89672c83f27a59e
```

Tüm sürüm özetleri: [SHA256SUMS.txt](https://github.com/ayhanblt/kloda/releases/download/v1.0.0/SHA256SUMS.txt)

</details>

<details>
<summary><strong>Android & iOS (Mobil Uygulamalar)</strong></summary>

1. **Mağazadan indirin:** Kloda uygulamasını Google Play (Android) veya Apple App Store (iOS) üzerinden kurun.
2. **İzinleri verin:** Yalnızca yedeklemek istediğiniz fotoğraf arşivi veya klasörler için okuma izinlerini onaylayın.
3. **Hedefinizi bağlayın:** Bilgisayarınızı QR kodla eşleştirin veya NAS/bulut hedefi ekleyin.

> [!NOTE]
> Resmi ücretsiz mobil mağaza sürümleri, yalnızca tamamlanan işlemler sonrasında ve katı günlük sınırlar içinde gösterilen banner'sız Google AdMob geçiş reklamları içerir. Masaüstü sürümlerinde hiç reklam bulunmaz.

</details>

---

## 3. Hızlı Başlangıç

1. **Kaynakları Seçin (Mobil):** `Kaynaklar (Sources)` sekmesinden Fotoğraf Arşivi, belirli albümler veya cihaz klasörlerini seçin.
2. **Zamanlamayı Belirleyin:**
   - **Canlı (Live):** Uygun Wi-Fi ve güç koşullarında otomatik arka plan eşitlemesi.
   - **Zamanlanmış (Scheduled):** Seçtiğiniz yerel saatte her 12 veya 24 saatte bir düzenli yedekleme.
3. **Bir Depolama Hedefi Ekleyin:**
   - **PC Masaüstü:** Mac/Windows üzerinde `Kloda → Eşleştirme (Pairing)` ekranını açın, telefondan QR kodu okutun ve masaüstünde yedek klasörünü onaylayın.
   - **NAS / Router / Bulut:** `Bağlantılar → Ekle (Connections → Add)` menüsünden herhangi bir V1 hedefini yapılandırın.
4. **Kurtarma Kodunuzu Saklayın:** `Ayarlar → Kurtarma Kodu (Recovery Code)` ekranını biyometrik doğrulama/parola ile açıp kodunuzu çevrimdışı güvenli bir yerde saklayın.

> [!WARNING]
> Merkezi sunucu olmadığı için kayıp yerel anahtarlar yalnızca sizin **Kurtarma Kodunuz** ile geri kazanılabilir.

---

## 4. Desteklenen V1 Hedefleri (9 Hedef)

| Hedef | Kategori | Bağlantı / Yetkilendirme | Teknik Notlar |
| :--- | :--- | :--- | :--- |
| **PC Masaüstü (LAN / Uzaktan)** | Masaüstü & LAN | `TLS 1.3 mTLS / WebRTC` | Doğrudan TLS 1.3 mTLS; ev dışındayken isteğe bağlı uçtan uca şifreli WebRTC geçişi |
| **SMB (SMB3)** | Masaüstü & LAN | `Şifreli SMB3` | NAS, ev sunucusu ve paylaşılan klasörlere şifreli yedekleme ve geri yükleme |
| **WebDAV** | Sunucu Protokolü | `HTTP(S) WebDAV` | Kök paylaşım (boş hedef yolu) ve otomatik `MKCOL` klasör oluşturma (router/NAS uyumlu) |
| **SFTP** | Sunucu Protokolü | `SSH Anahtarı / Parola` | SSH anahtarı veya parola ile kimlik doğrulama ve sunucu host-key parmak izi doğrulaması |
| **FTPS** | Sunucu Protokolü | `Explicit / Implicit TLS` | Explicit/Implicit TLS ile sunucu sertifika sabitleme ve doğrulama |
| **Nextcloud** | Sunucu Protokolü | `Yerleşik WebDAV` | Kendi barındırdığınız veya yönetilen Nextcloud sunucularıyla doğrudan WebDAV entegrasyonu |
| **Dropbox** | Bulut (PKCE) | `OAuth 2.0 PKCE` | Açık istemci (public client) OAuth 2.0 PKCE akışıyla yedekleme ve geri yükleme |
| **Microsoft OneDrive** | Bulut (PKCE) | `OAuth 2.0 PKCE` | Parçalı (chunked) yükleme oturumları ve yükleme sonrası SHA-256 bütünlük doğrulaması |
| **Yandex Disk** | Bulut (PKCE) | `OAuth 2.0 PKCE` | Mevcut dosyaların üzerine yazmayan güvenli yüklemeler ve asenkron durum sorgulama |

---

## 5. Gizlilik, Ağ ve Arka Plan Davranışı

### Hücresel Veri Politikası (Varsayılan: Yalnızca Wi-Fi)
Mobil veri üzerinden yedekleme varsayılan olarak kapalıdır. Seyahatte veya Wi-Fi dışındayken ihtiyaç duyarsanız `Ayarlar → Hücresel yedekleme (Settings → Cellular backup)` üzerinden açabilirsiniz.

### Ekran Kilitliyken Yedekleme (`AfterFirstUnlock`)

```mermaid
flowchart LR
  S1["1. Cihaz Yeniden Başlar<br/>Anahtarlar kilitli"] --> S2["2. İlk Kilit Açılışı<br/>AfterFirstUnlock yetkilendirmesi"]
  S2 --> S3["3. Ekran Kilitliyken Yedekleme<br/>Canlı ve 12/24 sa aktarım aktif"]
  S3 --> S4["4. Kurtarma Kodu<br/>Her zaman biyometrik/parola kilitli"]
```

### Kişisel Veri İçermeyen (PII-Free) Hata Bildirimi
Kloda arka planda hiçbir zaman sessizce telemetri veya hata günlüğü göndermez. Manuel olarak rapor paylaşmadan önce hassas alanlar otomatik maskelenir:

| Alan | Ham Cihaz Verisi | Maskelenmiş Rapor Önizlemesi |
| :--- | :--- | :--- |
| Kullanıcı Dizini | `/Users/ayhan/Pictures/2026` | `<HOME>/Pictures/2026` |
| Yerel IP Adresi | `192.168.1.42:8443` | `[REDACTED_IP]:8443` |
| E-posta Adresi | `kullanici@ornek.com` | `[REDACTED_EMAIL]` |
| Yetki Belirteci / Sorgu | `Authorization: Bearer eyJ... ?code=91a4` | `Authorization: [REDACTED] ?[REDACTED]` |

---

## 6. Sorun Giderme ve SSS

<details>
<summary><strong>Ev dışındayken eşleşmiş bilgisayar çevrimdışı (offline) görünüyor</strong></summary>

- **Olası Neden:** Uzaktan PC Erişimi (Cloudflare / TURN) iki cihazdan birinde kapalı olabilir veya masaüstü uygulaması sistem tepsisinde çalışmıyor olabilir.
- **Çözüm:**
  1. Hem Kloda Mobil hem de Kloda Masaüstü uygulamasında `Ayarlar → Uzaktan PC Erişimi (Cloudflare / TURN)` seçeneğinin açık olduğunu doğrulayın.
  2. Kloda Masaüstü’nün macOS menü çubuğunda veya Windows sistem tepsisinde çalıştığından emin olun.
  3. Bilgisayarın uyku moduna geçmediğini ve internet bağlantısının aktif olduğunu kontrol edin.

</details>

<details>
<summary><strong>Router WebDAV hedefi 404 veya 412 hatası döndürüyor</strong></summary>

- **Olası Neden:** Router WebDAV sunucusu belirtilen alt klasörü kök dışında bulamıyor veya kullanıcının `MKCOL` klasör oluşturma yetkisi eksik olabilir.
- **Çözüm:**
  1. Paylaşım köküne doğrudan yedekleme yapmak için hedef yol (*target path*) alanını tamamen boş bırakın.
  2. Özel bir alt klasör kullanacaksanız router panelinden WebDAV kullanıcısının `MKCOL` yazma/klasör oluşturma iznine sahip olduğunu doğrulayın.
  3. Bağlantı testi yaparak yazma iznini tekrar doğrulayın.

</details>

<details>
<summary><strong>iOS cihazında temiz kurulumla yeniden eşleştirme yapmak istiyorum</strong></summary>

- **Olası Neden:** iOS Keychain kayıtları uygulama kaldırıldığında sistemde kalabilir; Kloda bu durumu otomatik yönetir.
- **Çözüm:**
  1. Kloda’yı iOS cihazınızdan kaldırıp App Store’dan yeniden kurun.
  2. İlk açılışta Kloda eski Keychain kayıtlarını otomatik olarak temizler.
  3. Masaüstü uygulamasından yeni bir QR kod okutarak eşleştirmeyi yeniden tamamlayın.

</details>

---

## 7. Lisans ve Destek

- **Lisans:** [LICENSE (GNU AGPLv3 + Bölüm 7)](https://github.com/ayhanblt/kloda/blob/main/LICENSE)
- **Bildirimler ve Ticari Marka:** [TRADEMARK.md](https://github.com/ayhanblt/kloda/blob/main/TRADEMARK.md)
- **Güvenlik Bildirimi:** [SECURITY.md](https://github.com/ayhanblt/kloda/blob/main/SECURITY.md)
- **Gizlilik Politikası:** [kloda.app/privacy](https://kloda.app/privacy/)
- **Kullanım Koşulları:** [kloda.app/terms](https://kloda.app/terms/)
- **Destek & Hata Bildirimi:** [GitHub Issues](https://github.com/ayhanblt/kloda/issues) · [kloda.app/support](https://kloda.app/support/) · `ayhanbulut91@gmail.com`