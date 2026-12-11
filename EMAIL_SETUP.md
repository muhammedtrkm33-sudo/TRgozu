# Email Gönderme Konfigürasyonu - Setup Rehberi

## Düzeltilen Hatalar ✅
1. **Response gönderme hataları** - `return` ifadeleri eksikti (6 yer)
2. **Email konfigürasyonu dokümantasyonu** - `.env` dosyası daha açık hale getirildi

---

## Gmail Kullanarak Email Gönderme

### Adım 1: 2-Faktörlü Doğrulamayı Etkinleştirin
1. Google Hesabınıza giriş yapın: https://myaccount.google.com
2. Sol menüden **Güvenlik** seçin
3. "2-Adımlı Doğrulama"yı etkinleştirin

### Adım 2: Uygulama Şifresi Oluşturun
1. https://myaccount.google.com/apppasswords adresine gidin
2. Uygulama: **Mail** seçin
3. Cihaz: **Windows Bilgisayar** (veya kullandığınız sistem) seçin
4. **Şifre Oluştur** butonuna tıklayın
5. Verilen 16 karakterlik şifreyi kopyalayın

### Adım 3: .env Dosyasını Güncelleyin
`.env` dosyasını açın ve şu bilgileri girin. Render ortam değişkenlerinde ise aynı bilgileri `SMTP_*` değişkenleri ile tanımlayın.

Render ücretsiz web servisleri 25, 465 ve 587 SMTP portlarına giden bağlantıları engeller. Bu yüzden Render ücretsiz planda Gmail SMTP (`SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=587`) ile e-posta gönderilemez. Bu uygulama Render'da `RESEND_API_KEY` varsa e-postaları Resend'in HTTPS API'si üzerinden gönderir.

### Render ücretsiz planda e-posta (Resend API)

1. Resend hesabı açıp API key oluşturun: https://resend.com/api-keys
2. Resend'de e-posta göndermek için doğrulanmış bir gönderici/domain ayarlayın. Resend'in test göndericisi yalnızca kendi doğrulanmış hesabınıza e-posta gönderebilir; tüm vatandaşlara kod göndermek için kendi doğrulanmış göndericinizi kullanın.
3. Render > `tr-gozu` > **Environment** bölümünde `RESEND_API_KEY` ve `RESEND_FROM` ekleyin. `RESEND_FROM`, Resend'de doğrulanmış gönderici olmalı (ör. `TR-GOZU <noreply@alanadiniz.com>`).
4. `ADMIN_ACCESS_KEY` en az 16 karakter olmalı; `ADMIN_EMAIL` boş bırakılırsa yetkili giriş kodu `SMTP_USER` adresine gönderilir.
5. Değişiklikleri kaydedip servisi yeniden deploy edin. `RESEND_API_KEY` ayarlı olduğunda uygulama SMTP yerine Resend HTTPS API'sini kullanır.

API anahtarını ve e-posta parolalarını kaynak koduna veya Git'e eklemeyin. Ekran görüntülerinde veya sohbetlerde paylaşılan anahtarları iptal edip yenileyin.

```
SMTP_USER=sizin-email@gmail.com
SMTP_PASS=16karakterlikSifre
SMTP_FROM="TR-GOZU <sizin-email@gmail.com>"
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
PORT=10000
```

Vatandaş kaydı Gmail ile sınırlı değildir; e-posta sağlayıcınızın SMTP sunucusunu `SMTP_HOST`, `SMTP_PORT` ve `SMTP_SECURE` ile ayarlayın. Örneğin Gmail dışı hesaplar için ilgili sağlayıcının doğrulanmış SMTP bilgilerini kullanın. Vatandaş ve yetkili e-posta doğrulama kodları bir saat geçerlidir.

---

## Diğer Email Sağlayıcılar Kullanma

Eğer Gmail yerine başka bir SMTP sunucusu kullanmak istiyorsanız:

### Outlook/Hotmail:
```
EMAIL_USER=isim@outlook.com
EMAIL_PASS=sifre
EMAIL_HOST=smtp-mail.outlook.com
EMAIL_PORT=587
EMAIL_SECURE=false
```

### SendGrid:
```
EMAIL_USER=apikey
EMAIL_PASS=SG.your-api-key-here
EMAIL_HOST=smtp.sendgrid.net
EMAIL_PORT=587
EMAIL_SECURE=false
```

### Mailgun:
```
EMAIL_USER=postmaster@mg.yourdomain.com
EMAIL_PASS=password
EMAIL_HOST=smtp.mailgun.org
EMAIL_PORT=587
EMAIL_SECURE=false
```

---

## E-posta Gönderimini Test Etme

1. Render'da `RESEND_API_KEY` ve Resend'de doğrulanmış `RESEND_FROM` değerlerinin bulunduğunu, son deploy'un tamamlandığını kontrol edin.
2. Şifre sıfırlama isteği gönderin ve Render **Logs** bölümüne bakın.
3. `Email accepted by API` kaydı, Resend'in isteği aldığını gösterir; kesin teslimat durumunu Resend panelindeki **Emails** bölümünden kontrol edin.
4. `Email API delivery failed` kaydındaki HTTP durum kodunu ve Resend panelindeki hatayı kontrol edin.
5. `Password reset skipped: account not found` görünüyorsa bu e-posta adresi uygulamanın SQLite veritabanında kayıtlı değildir.

Resend'in deneme göndericisi yalnızca Resend hesabında doğrulanmış alıcıya e-posta gönderebilir. Herhangi bir vatandaşın adresine gönderim için kendi domaininizi Resend'de doğrulayın ve o domaindeki gönderici adresini `RESEND_FROM` olarak kullanın.

---

## Sorun Giderme

### "Email yapılandırması eksik" hatası
- `EMAIL_USER` ve `EMAIL_PASS` değerlerinin `.env` dosyasında olduğundan emin olun
- Placeholder değerler ("your-email@gmail.com") yerine gerçek bilgiler kullanın
- Render ücretsiz plandaysa SMTP yerine `RESEND_API_KEY` ve Resend'de doğrulanmış `RESEND_FROM` ayarlayın

### SMTP bağlantı hatası
- EMAIL_USER, EMAIL_PASS, EMAIL_HOST, EMAIL_PORT değerlerini kontrol edin
- EMAIL_SECURE değerinin doğru olduğundan emin olun
- Güvenlik duvarı/proxy ayarlarını kontrol edin
- Render ücretsiz planda SMTP portları kapalıdır; Resend API kullanın veya Render servis planınızı yükseltin.

### Email gönderilmiyor ama hata yok
- Render'da ortam değişkenlerini güncelledikten sonra servisi redeploy edin.
- Render Logs ve Resend **Emails** teslimat durumunu kontrol edin.

---

## Güvenlik Notu
- `.env` dosyasını **asla** Git'e yüklemez, `.gitignore` dosyasına ekleyin
- Şifreler ve API anahtarlarını hiçbir yere commit etmeyin
- `.env.example` dosyası sadece örnek değerleri içermeli
