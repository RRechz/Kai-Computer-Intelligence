<div align="center">

# 🖥️ Kai Computer Intelligence

**Connect your Windows PC to AirNote — safely, privately, and in natural language.**

[![Release](https://img.shields.io/badge/release-v0.2.0--beta-2563EB?style=for-the-badge)](https://github.com/RRechz/Kai-Computer-Intelligence/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/RRechz/Kai-Computer-Intelligence/releases/latest)
[![Access](https://img.shields.io/badge/Local%20BETA-AirNote%20Pro-7C3AED?style=for-the-badge)](https://play.google.com/store/apps/details?id=com.babelsoftware.airnote.app)
[![Languages](https://img.shields.io/badge/UI-English%20%7C%20T%C3%BCrk%C3%A7e-0F766E?style=for-the-badge)](#-türkçe)

<p>
  <a href="#-english"><strong>🇬🇧 English</strong></a> •
  <a href="#-türkçe"><strong>🇹🇷 Türkçe</strong></a> •
  <a href="https://github.com/RRechz/Kai-Computer-Intelligence/releases/latest"><strong>⬇️ Download Installer (.exe)</strong></a>
</p>

</div>

---

## 🇬🇧 English

### What is Kai Computer Intelligence?

**Kai Computer Intelligence** is the lightweight Windows background companion for **AirNote**. Instead of only chatting about your work, Kai can inspect, organize, edit, and run allowlisted developer checks inside the exact folders you authorize — directly from your phone over an encrypted local Wi-Fi connection.

> **BETA Notice:** Local Wi-Fi BETA (`v0.2.0-beta`) is currently available exclusively to **AirNote Pro** subscribers on **AirNote v1.10.0+**.

### ⚡ Quick Setup (3 Steps)

| Step | Action |
| :---: | :--- |
| **1** | **Install** [`KaiComputerAgent-0.2.0-beta-windows-x64-setup.exe`](https://github.com/RRechz/Kai-Computer-Intelligence/releases/latest) on Windows (per-user installer, no admin required). |
| **2** | **Authorize a Folder** in the **General** tab (up to 8 workspaces). Kai can only touch folders you explicitly add. |
| **3** | **Scan the QR Code** from the **Connect** tab using **AirNote → Settings → Kai Intelligence → Computer Intelligence** on the same Wi-Fi network. |

### ✨ Key Capabilities

- **🧠 Natural-Language Workspace Tasks:** Ask Kai in everyday English or Turkish to read, summarize, search, create, edit, append, move, or delete files inside your authorized folders.
- **🔄 Automatic Recovery & 1-Tap Restore:** Every file modification or deletion creates a byte-for-byte backup under `.airnote-recovery/` that you can restore in one tap from mobile or PC.
- **🌿 Read-Only Git Inspection:** Check `git status`, `git diff`, and `git log` without leaving your chat.
- **⌨️ Allowlisted Command Runner (Optional):** Disabled by default. Shell access (`cmd`, `powershell`, `bash`) is blocked; only allowlisted build/test tools (`gradlew`, `npm`, `pytest`, `node --test`, `cargo`, `go`, `flutter`, etc.) can run — and every command requires explicit approval on your phone.
- **✅ Device-Scoped "Approve for Me":** Synchronized between your phone and PC for routine workspace edits; permanent deletion and commands always ask explicit approval.
- **🌍 Bilingual Desktop UI:** Automatically follows your Windows language (**English / Türkçe**) with an instant in-app switcher.

### 🔐 Security First

| Protection | How It Works |
| :--- | :--- |
| **Encrypted Local Transport** | Self-signed TLS with SHA-256 certificate pinning (`airnote-kai://pair?v=2`) over your local Wi-Fi. |
| **Protected Credentials** | Device keys and paired tokens are encrypted with **Windows DPAPI** (`CurrentUser`). |
| **Strict Folder Sandbox** | Symlink/traversal escapes and hidden system paths are blocked; no admin privileges are requested. |
| **Instant Controls** | Pause, **Emergency Stop** (terminates active subprocesses immediately), or revoke all devices from the system tray at any time. |

### 👑 Subscription Roadmap

| Plan | Connection Scope | Status |
| :--- | :--- | :--- |
| **Free / Plus** | Same Wi-Fi (Local PC ↔ Mobile) | Opening after Local BETA stabilizes |
| **Pro** | Same Wi-Fi + Remote Internet Access (Firebase) | **Local BETA Live Now** · Remote coming next |
| **Max** | Same Wi-Fi + Remote + Azure Virtual PC | Coming soon |

*(Screen/mouse UIA Computer Use is disabled in `0.2.0-beta` and planned for a future update.)*

### 🛡️ Windows SmartScreen & Firewall Notes

- **SmartScreen:** Because this early BETA installer is not yet code-signed, Windows SmartScreen may show a warning on first launch. Verify the SHA-256 checksum below, then click **More info → Run anyway**.
- **Windows Firewall:** If your phone cannot reach your PC on the same Wi-Fi, click **Firewall Rule** in the app's **Connect** tab to copy the `netsh` rule for **TCP `48731`** and **UDP `48732`**.
- **SHA-256 (`KaiComputerAgent-0.2.0-beta-windows-x64-setup.exe`):**
  ```text
  29D2FE9B4DCE7CD5F6C1F54A082939122EB4FE29F0C242D7C86C2F326EBAEF6E
  ```

---

## 🇹🇷 Türkçe

### Kai Computer Intelligence Nedir?

**Kai Computer Intelligence**, **AirNote** için geliştirilmiş hafif bir Windows arka plan ajanıdır. Kai yalnızca sorularını yanıtlamakla kalmaz; aynı Wi-Fi ağı üzerindeki şifreli yerel bağlantı üzerinden, **yalnızca senin izin verdiğin klasörlerde** doğal dille dosya okuyabilir, düzenleyebilir, satır ekleyebilir, Git durumunu inceleyebilir ve izinli geliştirici testlerini çalıştırabilir.

> **BETA Notu:** Aynı Wi-Fi Yerel BETA (`v0.2.0-beta`), şu anda **AirNote v1.10.0+** sürümünde yalnızca **AirNote Pro** abonelerine açıktır.

### ⚡ Hızlı Kurulum (3 Adım)

| Adım | Yapılacak İşlem |
| :---: | :--- |
| **1** | Windows için [`KaiComputerAgent-0.2.0-beta-windows-x64-setup.exe`](https://github.com/RRechz/Kai-Computer-Intelligence/releases/latest) kurulum dosyasını indirip kur (kullanıcı bazlı kurulum, yönetici izni gerekmez). |
| **2** | **Genel** sekmesinden en fazla 8 izinli çalışma klasörü seç. Kai yalnızca senin eklediğin klasörlere erişebilir. |
| **3** | Aynı Wi-Fi ağındayken **AirNote → Ayarlar → Kai Intelligence → Computer Intelligence** ekranından **Bağlantı** sekmesindeki QR kodu tara. |

### ✨ Öne Çıkan Özellikler

- **🧠 Doğal Dille Çalışma Alanı Yönetimi:** Günlük Türkçe veya İngilizce konuşarak izinli klasörlerde dosya oku, özetle, ara, oluştur, düzenle, sonuna satır ekle, taşı veya sil.
- **🔄 Otomatik Kurtarma Yedeği & Tek Tıkla Geri Yükleme:** Her dosya değişikliği ve silme öncesinde `.airnote-recovery/` altına birebir yedek alınır; telefon veya PC'den tek dokunuşla geri yüklenebilir.
- **🌿 Salt-Okunur Git İnceleme:** Sohbetten çıkmadan `git status`, `git diff` ve `git log` çıktıları al.
- **⌨️ Kontrollü Komut Çalıştırıcısı (İsteğe Bağlı):** Varsayılan olarak kapalıdır. `cmd`/`PowerShell`/`bash` kesinlikle kapalıdır; yalnızca izinli geliştirici araçları (`gradlew`, `npm`, `pytest`, `node --test`, `cargo`, `go`, `flutter` vb.) çalışabilir ve her komut telefonda açık onay ister.
- **✅ Cihaz Bazlı "Benim Yerime Onayla":** Telefon ve PC arasında eşitlenir; olağan dosya düzenlemelerini hızlandırırken silme ve komutlar daima açık onay ister.
- **🌍 Türkçe ve İngilizce Arayüz:** Windows dilini otomatik algılar; **Genel** sekmesinden tek tıkla `Sistem / Türkçe / English` değiştirilebilir.

### 🔐 Güvenlik Mimarisi

| Koruma | Nasıl Çalışır? |
| :--- | :--- |
| **Şifreli Yerel Bağlantı** | Aynı Wi-Fi üzerinde SHA-256 sertifika pinlemeli TLS (`airnote-kai://pair?v=2`). |
| **Korumalı Kimlik Bilgileri** | Cihaz anahtarları ve eşleştirme belirteçleri **Windows DPAPI** (`CurrentUser`) ile şifrelenir. |
| **Sıkı Klasör Yalıtımı** | Yol kaçışı (`..`), symlink ve gizli sistem dizinleri engellenir; yönetici yetkisi istenmez. |
| **Anında Kontrol** | Sistem tepsisinden dilediğin an **Duraklat**, **Acil Durdur** (aktif alt süreçleri anında keser) veya tüm cihaz eşleşmelerini kaldır. |

### 👑 Abonelik Yol Haritası

| Plan | Bağlantı Kapsamı | Durum |
| :--- | :--- | :--- |
| **Free / Plus** | Aynı Wi-Fi (Yerel PC ↔ Mobil) | Yerel BETA kararlı hale gelince açılacak |
| **Pro** | Aynı Wi-Fi + İnternet Üzerinden Uzaktan (Firebase) | **Yerel BETA Şu An Aktif** · Uzaktan erişim yakında |
| **Max** | Aynı Wi-Fi + Uzaktan + Azure Virtual PC | Yakında |

*(Ekran/fare/klavye tabanlı UIA Computer Use özelliği `0.2.0-beta`'da kapalıdır ve sonraki güncellemelerde açılacaktır.)*

### 🛡️ Windows SmartScreen ve Güvenlik Duvarı Notları

- **SmartScreen:** Bu erken BETA kurulum paketi henüz kod imzasız olduğu için Windows SmartScreen ilk çalıştırmada uyarı gösterebilir. Aşağıdaki SHA-256 özetini doğrulayıp **Ek bilgi → Yine de çalıştır** adımıyla kurabilirsin.
- **Güvenlik Duvarı:** Telefonun aynı Wi-Fi'da PC'ye ulaşamazsa PC uygulamasındaki **Bağlantı → Güvenlik Duvarı** düğmesine basarak **TCP `48731`** ve **UDP `48732`** izin kuralını tek tıkla kopyalayabilirsin.
- **SHA-256 (`KaiComputerAgent-0.2.0-beta-windows-x64-setup.exe`):**
  ```text
  29D2FE9B4DCE7CD5F6C1F54A082939122EB4FE29F0C242D7C86C2F326EBAEF6E
  ```

---

<div align="center">
  Made with 💙 by <strong>Babel Software</strong> · <a href="https://play.google.com/store/apps/details?id=com.babelsoftware.airnote.app">AirNote on Google Play</a>
</div>
