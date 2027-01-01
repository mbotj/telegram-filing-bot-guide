# Telegram Bildirim botu · Kullanım kılavuzu

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · **Türkçe** · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Raporlama sınırları, personel ve gruplar tarafından siparişleri yönetin. Raporları önizleyin ve yayınlayın, müşterinin onayını alın ve her iki taraf tarafından da tamamlanma veya iptal izleyin. Limitler sadece muhasebe kayıtları. Hiçbir para tutulmuyor ya da transfer edilmemektedir.

[Ürün sayfası](https://krgbot.com/intl/tr/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=filing_tr) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tüm botlar](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/tr.md)

## Özellikler

- Grup numarası, para birimi, ödeme yöntemi, limit ve etkinleştirme durumunu ayarlayınız. Kullanılmış ve mevcut miktarları kontrol edin.
- Grup üyeleri, Telegram yöneticileri ve grup tarafından raporlama izinlerini yönetin.
- Müşteri UID, miktarı, bitiş tarihi, grup temsilcisi, proje ve ek kuralları gir. Yayınlanmadan önce önizleme.
- Müşteri onayını, her iki taraf tarafından da tamamlanmasını veya iptal edilmesini, iptal edilmesini reddetmesini ve siparişin durumuna göre karşılıklı incelemeleri takip edin.
- Görüntü detayları, duruma göre filtreleme, istatistikleri gözden geçirme ve kayıtları ihraç et. Arşivleme tarihi koruyor. Silmeden önce önizlemeyi kontrol edin.
- Limiti asla kullanılan miktarı aşma. Açık raporları kontrol et ve geri yüklemeden önce kullanımı ayarla.

## Kullanım kılavuzu

### 1. Günlük işlemler

Ana bottan bildirim örneği oluşturup o örneğin anahtarıyla girin. Çalışma, Token ve anahtarlar ana bot kişisel merkezinde yönetilir; girişler ayrıdır. Botu grup yöneticisi yapın, “公群报备” gönderin, grubu seçip izinleri kontrol ederek kaydedin; bulunmazsa grup ID girin. Numara, para birimi, ödeme yöntemi, etkinlik ve kapasiteyi denetleyin. Personel ve Telegram yöneticilerini grup başına yetkilendirin. Salt okunur hesap yayımlayamaz veya ayar değiştiremez; herkes yetki sınırında çalışır.

### 2. Mesajlar ve ayarlar

Müşteri UID zorunlu, kullanıcı adı isteğe bağlıdır. Tutar, bitiş veya süre, grup tarafı, proje ve tasarım teslim/kabul koşulları gibi ek kuralları girin. Grup, müşteri, para birimi, tutar ve süreyi önizleyip yayımlayın. Yayın müşteri onayı değildir. Ayrıntıda müşteri onayını ve iki tarafın tamamlamasını veya iptalini takip edin. Tamamlama, iptal, iptali reddetme ve karşılıklı değerlendirme durum ve kimliğe bağlıdır; tek taraflı işlem süreci bitirmez.

### 3. Kontrol ve izinler

Kapasite kullanımı kaydeder, para tutmaz, garanti veya transfer yapmaz. Kullanımın altına indirilemez; geçmiş korunur. Grup/duruma göre ayrıntı ve istatistik sorgulayıp dışa aktarın. Arşiv sipariş ve tutar istatistiklerini korur. Güvenli sıfırlama: açık bildirimleri listeleyip tek tek çözün, sıfır kullanım ve tutarlı hesabı yeniden kontrol edin, sonra önizleyip onaylayın. Toplu iptal veya devam eden kullanımı silme yoktur. Silme, normal sorgu/istatistik/dışa aktarımdan kaldırır; açıkları iptal ederek kapasiteyi bırakır. Denetim ve yedekler kalır, eski mesaj işlemleri geçersizdir. Önizlemeyi kontrol edin; boş grup ayarını silmek sipariş arşivlemekten farklıdır.

## Sık sorulan sorular

### Her şey bir arada bot için anahtarla giriş yapabilir miyim?

Özel raporlama giriş sayfasında raporlama botunun kendi yönetim anahtarına sahip olun.

### Bir gruba nasıl bağlanırım?

Bu bot'u grup yöneticisi olarak ekle ve grupta halka açık grup raporlamasını aç. Ayarlarda grubu seçin, izinleri kontrol edin ve kaydedin. Eğer grup yoksa ID grubunu giriniz.

### Bir müşteri kullanıcı adı UID'in yerini alabilir mi?

Hayır. Müşteri UID'si gereklidir ve kullanıcı adı seçicidir. Yayınlamadan önce kimlik, miktar, para birimi ve süreyi kontrol edin.

### Bir raporu nasıl tamamlarım ya da iptal ederim?

Siparişin ayrıntıları içinde tamamlanma veya iptal talebi. Her iki tarafın da onaylarını sipariş durumuna ve izinlere göre kontrol edin. Süreci başlatmak anlaşmayı doğrulamaz.
