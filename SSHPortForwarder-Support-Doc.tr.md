<!-- lang-nav -->
🌐 [English](SSHPortForwarder-Support-Doc.md) · [العربية](SSHPortForwarder-Support-Doc.ar-SA.md) · [Deutsch](SSHPortForwarder-Support-Doc.de-DE.md) · [Español](SSHPortForwarder-Support-Doc.es-ES.md) · [Français](SSHPortForwarder-Support-Doc.fr-FR.md) · [Italiano](SSHPortForwarder-Support-Doc.it.md) · [日本語](SSHPortForwarder-Support-Doc.ja.md) · [한국어](SSHPortForwarder-Support-Doc.ko.md) · [Nederlands](SSHPortForwarder-Support-Doc.nl-NL.md) · [Português (BR)](SSHPortForwarder-Support-Doc.pt-BR.md) · [Русский](SSHPortForwarder-Support-Doc.ru.md) · [ภาษาไทย](SSHPortForwarder-Support-Doc.th.md) · **Türkçe** · [简体中文](SSHPortForwarder-Support-Doc.zh-Hans.md) · [繁體中文](SSHPortForwarder-Support-Doc.zh-Hant.md)

---
<!-- /lang-nav -->

# SSH Port Forwarder Destek Dokümanı

## Başlarken

SSH Port Forwarder (SSHPortForwarder), SSH port yönlendirmeleri ve SOCKS proxy'leri oluşturan bir macOS uygulamasıdır. Uzak sunucuları, portları ve kimlik doğrulamayı (şifre veya özel anahtar) yapılandırırsınız, ardından terminalden ayrılmadan veya SSH yapılandırmanızı değiştirmeden yerel bir port veya SOCKS proxy'si elde etmek için bir yönlendirmeyi başlatırsınız. Uygulama, hızlı başlatma/durdurma için menü çubuğunda çalışabilir. Yapılandırmalarınız, şifreleriniz (Keychain'de) ve anahtar dosya erişiminiz Mac'inizde kalır; uygulama verilerinizi yüklemez.

## SSH Port Forwarder ile Başlamak İçin

1. Uygulamayı indirin ve kurun (App Store'dan veya dağıtım kanalınızdan).
2. Uygulamayı başlatın. Yapılandırmaları yönetmek için ana pencereyi veya hızlı erişim için menü çubuğu simgesini kullanabilirsiniz.
3. Bir yönlendirme yapılandırması ekleyin veya seçin:
   - Bir ad, uzak sunucu, SSH portu (varsayılan 22) ve kullanıcı adı girin.
   - Kimlik doğrulama için **Şifre** veya **Özel Anahtar** seçin. Özel anahtar kullanıyorsanız, anahtar dosyanızı seçmek için anahtar yolunun yanındaki **Gözat** düğmesini kullanın (uygulamanın sandbox altında ona erişebilmesi için gereklidir).
   - **SOCKS Proxy** (yerel SOCKS proxy'si) veya **Yerel Yönlendirme** (belirli bir uzak portu yerel bir porta yönlendirme) seçin ve yerel portu (ve Yerel Yönlendirme için uzak portu) ayarlayın.
4. İsteğe bağlı olarak, başlamadan önce SSH bağlantısını doğrulamak için **Test** kullanın.
5. Yönlendirmeyi başlatmak için **Başlat**'a tıklayın. Hızlıca yönlendirmeleri başlatmak veya durdurmak için menü çubuğu simgesini kullanın.
6. Yapılandırmanızı kaydedin, böylece kalıcı olur; bir şifre kullanıyorsanız, sistem Keychain'inde saklanır.

## Önemli: Özel anahtar dosyası ve yeniden seçim

**Özel Anahtar** kimlik doğrulaması kullanıyorsanız ve uygulamada bir anahtar dosyası seçtiyseniz:

- Uygulama, o dosyaya erişimi bir sistem yer işareti (yol + dosya kimliği) aracılığıyla hatırlar.
- **Eğer o anahtar dosyasını silerseniz ve ardından aynı isimde (veya aynı yolda) yeni bir dosya oluşturursanız, uygulama hala eski dosyayı işaret eder.** Yer işareti geçersiz hale gelebilir veya yanlış dosyayı işaret edebilir.
- **Anahtar dosyasını istemcide yeniden seçmelisiniz:** yapılandırmayı açın, anahtar yolunun yanındaki **Gözat**'a tıklayın, yeni anahtar dosyasını seçin, ardından **Kaydet**'e tıklayın. Aksi takdirde uygulama bağlantı kuramayabilir veya izin hataları gösterebilir.

## Sorun Giderme

- **Bağlantı veya kimlik doğrulama başarısız oluyor**
  - Uzak sunucuyu, SSH portunu ve kullanıcı adını kontrol edin.
  - Şifre kimlik doğrulaması için: şifrenin doğru olduğundan ve kaydedildiğinden (Keychain) emin olun.
  - Özel anahtar için: anahtarı **Gözat** ile seçtiğinizden, anahtar formatının desteklendiğinden (OpenSSH veya PEM) emin olun ve eğer anahtarın bir parolası varsa, istendiğinde girin. Anahtar dosyasını değiştirdiyseniz (örneğin aynı isimde bir dosyayı silip yeniden oluşturduysanız), anahtar dosyasını uygulamada yeniden seçin ve kaydedin.

- **“Anahtar dosyasını okuma izni yok” veya anahtar ile ilgili hatalar**
  - Özel anahtar dosyanızı yeniden seçmek için **Gözat** düğmesini kullanın, ardından kaydedin. Bu aynı zamanda anahtar dosyasını değiştirdikten sonra da gereklidir (örneğin aynı yol/isimde yeni bir anahtar).

- **Yerel port kullanımda**
  - Yapılandırmada başka bir yerel port seçin veya mevcut portu kullanan uygulamayı durdurun.

- **Yönlendirme başlamıyor veya “bağlanıyor” durumunda kalıyor**
  - SSH bağlantısını doğrulamak için **Test** çalıştırın. Güvenlik duvarını ve ağı kontrol edin. Uzak sunucunun SSH'ye izin verdiğinden ve Yerel Yönlendirme için uzak portun doğru olduğundan emin olun.

- **Menü çubuğu simgesi veya ana pencere**
  - Uygulama sadece menü çubuğu simgesi ile çalışabilir. Yapılandırma yapmak veya yönlendirmeleri başlatıp durdurmak için menüyü kullanarak tam pencereyi açın.

## Geri Bildirim ve Öneriler

SSH Port Forwarder'ı geliştirmek için geri bildirimlerinize ve önerilerinize değer veriyoruz.  
Herhangi bir fikriniz veya öneriniz varsa, lütfen bunları **aidoge@yeah.net** adresine gönderin.

SSH Port Forwarder'ı kullandığınız için teşekkür ederiz!