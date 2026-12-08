# Tablet Kontrol

Çocuğunuzun Android tabletini kendi telefonunuzdan (iPhone veya Android) yönetmenizi sağlayan ebeveyn denetimi uygulaması.

**⬇️ [Son sürümü indir](https://github.com/Celal84/TabletKontrol-APK/releases/latest)** → `TabletKontrol_vX.Y.Z.apk`

Bu repoda kaynak kod yoktur; yalnızca kurulum dosyaları (Releases) ve bu rehber bulunur.

## Ne yapar?

- YouTube'da yaşa uygun olmayan videoları (başlık ve kanala göre) bulanık bir perdeyle kapatır.
- Günlük ekran süresi sınırı, uyku saati, uygulama engelleme.
- Telefonunuzdan her yerden: anlık durum, canlı ekran, uzaktan dokunma, kilitleme, izleme geçmişi, tüm ayarlar.
- Hesap ve şifre yok: telefon tabletle bir QR kod üzerinden eşleşir, veriler uçtan uca şifrelidir (AES-256-GCM).

Gerekenler: Android 8 veya üstü bir tablet (canlı ekran için Android 11+), internet bağlantısı ve tarayıcısı olan bir telefon. Telefona uygulama kurulmaz.

## Kurulum (~5 dakika, ebeveyn yapar)

### 1. APK'yı tablete kurun
1. Tabletin tarayıcısında bu sayfayı açın, **[Son sürümü indir](https://github.com/Celal84/TabletKontrol-APK/releases/latest)** bağlantısından `.apk` dosyasını indirin ve açın.
2. “Bu kaynaktan yüklemeye izin ver” istenirse izin verin, sonra **Yükle**.

> **Play Protect uyarısı çıkarsa**
> Uygulama Play Store'da olmadığı için Google “Bilinmeyen geliştirici” veya “Uygulama taransın mı?” diye sorabilir.
> - Tarama önerilirse **Tara**'ya basın, bitince **Yükle**.
> - “Engellendi” / “Güvenli olmayan uygulama” denirse aynı pencerede **Diğer ayrıntılar › Yine de yükle**'yi seçin.
>
> Bu uyarı, erişilebilirlik izni kullanan ve mağaza dışından kurulan uygulamalarda normaldir.

### 2. Ebeveyn PIN'i belirleyin
Uygulamayı açınca önce bir **ebeveyn PIN'i** istenir (en az 4 rakam; `1234` kabul edilmez). Bu PIN ayar ekranını ve tabletteki kilidi açar; çocuğunuzun bilmediği bir PIN seçin.

### 3. İzinleri verin
**Kurulum** bölümünde yalnızca eksik adımlar görünür:

1. **Erişilebilirlik ayarlarını aç** → önce iznin ne için kullanıldığını anlatan ekran çıkar → **Kabul ediyorum** → listeden *Tablet Kontrol* → Aç.
2. **Bildirim erişimini aç** → *Tablet Kontrol* → İzin ver (izlenen videonun başlığını okumak için).
3. **Pil kısıtlamasını kaldır** → İzin ver (sistem uygulamayı arka planda kapatmasın diye).

> **Android 13 ve üstü: “Kısıtlanmış ayar” uyarısı çıkarsa**
> Android, mağaza dışından kurulan uygulamalarda erişilebilirlik ve bildirim erişimini önce engeller.
> 1. Uyarıyı **Tamam** ile kapatın.
> 2. *Ayarlar › Uygulamalar › Tablet Kontrol* sayfasını açın.
> 3. Sağ üstteki **⋮** menüsünden **Kısıtlanmış ayarlara izin ver**'e dokunun, ekran kilidinizi girin.
> 4. Uygulamaya dönüp izin adımını yeniden deneyin.
>
> ⋮ menüsü yalnızca uyarıyı bir kez gördükten sonra görünür. Xiaomi / HyperOS tabletlerde aynı seçenek uygulama bilgisi sayfasının altında olabilir.

> **Xiaomi / Redmi / POCO:** Ayrıca *Ayarlar › Uygulamalar › Tablet Kontrol › Otomatik başlatma*'yı açın ve *Pil tasarrufu*'nu **Kısıtlama yok** yapın.

### 4. Telefonunuzu bağlayın
1. Çocuğun yaşını girip **Kaydet**'e basın.
2. **Telefonu bağla**'ya basın; bir QR kod çıkar.
3. QR kodu telefonunuzun kamerasıyla okutun; panel tarayıcıda açılır ve eşleşir.
4. Paneli ana ekrana ekleyin:
   - **iPhone:** Safari › **Paylaş** › **Ana Ekrana Ekle**
   - **Android:** Chrome › **⋮** › **Ana ekrana ekle**

Tablette üst kart yeşil **“✅ Koruma açık”** olduğunda kurulum bitmiştir. Süre sınırı, uyku saati, listeler ve diğer her şey telefondaki panelden yönetilir.

> QR kod ve panel bağlantısı bir anahtardır: fotoğrafını veya bağlantıyı kimseyle paylaşmayın. Şüphe duyarsanız tablette **Bağlantıyı yenile**'ye basın.

## Güncelleme

Uygulama açılışta yeni sürüm olup olmadığına bakar. Yeni sürüm varsa ayar ekranının üstünde **Güncelle** düğmesi belirir: basınca dosya iner ve sistemin kurulum ekranı açılır. Ayarlarınız ve eşleşmeniz korunur.

> 2.3 veya daha eski bir sürümden geliyorsanız: bu sürümler farklı bir anahtarla imzalandığı için bir kez kaldırıp 2.4.0 veya üstünü yeniden kurmanız gerekir.

## Gizlilik

- Uygulama; açık uygulamanın adını, izlenen videonun başlığını/kanalını, kullanım sürelerini ve (yalnızca siz panelde **Ekran** sekmesini açtığınızda) ekran görüntüsünü, yalnızca sizin eşleştirdiğiniz panele gönderir.
- Bu veriler tablette, QR koddaki anahtarla şifrelenir; aradaki sunucu içeriği göremez.
- Yazılan metinler, şifreler ve diğer uygulamaların içeriği okunmaz. Reklam ve izleme yoktur.

## Bilinen sınırlar

- Filtre videonun başlığına ve kanal adına bakar; görüntüyü analiz etmez.
- Tabletin ekranı kapalıyken canlı ekran görüntüsü alınamaz.
- Uygulamanın kaldırılmasını tamamen engellemez; koruma kapatılırsa panelde uyarı görünür.

## Uygulama kimliği

- Paket adı: `com.tabletkontrol`
- İmza sertifikası SHA-256: `A6:07:53:A9:52:E4:01:41:DF:71:3B:39:64:76:BF:AF:40:8D:BF:D1:6C:0D:3E:C6:07:FB:03:33:BF:18:05:9C`
