# ALPAĞUT XDR 
### Autonomous Endpoint Defense Core

**İşletim Sistemi:** Windows 10 / Windows 11

## 1. Proje Hakkında

ALPAĞUT XDR, bilgisayarları gelişmiş siber tehditlere, zararlı yazılımlara ve fidye yazılımı saldırılarına karşı korumak amacıyla geliştirilmiş yerli bir EDR/XDR güvenlik platformudur.

Proje; çekirdek seviyesinde koruma, gerçek zamanlı süreç analizi, bellek güvenliği, ağ koruması ve merkezi güvenlik yönetimi özelliklerini bir araya getirir.

## 2. Sistem Gereksinimleri

- Windows 10
- Windows 11
- Gerekli işlemler için yönetici yetkisi
- Kurulum paketindeki dosyalar ve klasörler

## 3. Önemli Dosyalar

**DİKKAT: Aşağıdaki dosya adları kesinlikle değiştirilmemelidir!**

| Dosya | Görevi |
|---|---|
| `Kurulum dosyası` | ALPAĞUT XDR kurulum dosyası |
| `canavar` | ALPAĞUT XDR teknik raporu |

### Önemli Uyarı

Kurulum ve rapor dosyalarının isimleri proje tarafından beklenen dosya düzeninin korunması amacıyla belirlenmiştir.

- `Kurulum dosyası` adı kesinlikle değiştirilmemelidir.
- `Canavar` adı kesinlikle değiştirilmemelidir.
- Dosya uzantıları değiştirilmemelidir.
- Dosyalar yeniden adlandırılmamalı veya gerekli klasör yapısından ayrılmamalıdır.

**Dosya isimlerinin veya uzantılarının değiştirilmesi, programın gerekli dosyaları bulamamasına ve kurulumun düzgün çalışmamasına neden olabilir.**

## 4. Kurulum Talimatları

1. Bilgisayarınızın Windows 10 veya Windows 11 kullandığından emin olun.
2. `Kurulum dosyası` isimli dosyayı bulun.
3. Dosyanın adını veya uzantısını değiştirmeyin.
4. Kurulum dosyasını çalıştırın.
5. Windows yönetici izni isterse, yalnızca dosyanın güvenilir ve doğrulanmış olduğundan eminseniz izin verin.
6. Kurulum ekranındaki yönergeleri takip edin.
7. Kurulum tamamlandıktan sonra uygulamanın düzgün başlatıldığını kontrol edin.

Not: Kurulum dosyasında neler yapman gerektiği yazıyordur

## 5. ALPAĞUT XDR Özellikleri

**Çekirdek Seviyesinde Koruma**
- Windows çekirdek seviyesinde güvenlik.
- Kritik sistem süreçlerinin korunması.
- Şüpheli süreçlerin denetlenmesi.

**Gelişmiş Tehdit Tespiti**
- Gerçek zamanlı süreç izleme.
- Process Injection tespiti.
- Bellek bütünlüğü analizi.
- Şüpheli davranışların tespiti.

**Fidye Yazılımı Koruması**
- Copy-on-Write (CoW) dosya koruma mekanizması.
- Şüpheli dosya değişikliklerinin izlenmesi.
- Dosya kurtarma mekanizması.

**Ağ Güvenliği**
- Windows Filtering Platform (WFP) entegrasyonu.
- Şüpheli ağ bağlantılarının denetlenmesi.
- Ağ izolasyonu.

**Merkezi Güvenlik Yönetimi**
- Alpagut.CentralServer altyapısı.
- gRPC tabanlı iletişim.
- Merkezi güvenlik olaylarının takibi.
- OCSF v1.1 desteği.

## 6. Teknik Altyapı

- C# / .NET
- Windows Driver Kit (WDK)
- Windows Minifilter Driver
- Native ETW
- Windows Filtering Platform (WFP)
- WPF
- SQLite WAL
- ClickHouse
- HTTP/2 ve gRPC
- ECDSA P-256
- AES-256-GCM

## 7. Güvenlik Uyarıları

Proje içerisinde bulunan sertifika ve sürücü işlemleri, Windows'un güvenlik mekanizmalarını etkileyebilir.

Yönetici yetkisi gerektiren işlemler yalnızca güvenilir proje dosyalarıyla ve geliştiricinin yönergelerine uygun şekilde gerçekleştirilmelidir.

Test Signing gibi özel sürücü test ayarları, normal kullanıcı kurulumu için varsayılan bir gereklilik değildir.

## 8. Sorun Giderme

Kurulum sırasında sorun yaşanması durumunda:

- `Kurulum dosyası` adının değiştirilmediğini kontrol edin.
- `Canavar` dosyasının adının değiştirilmediğini kontrol edin.
- Dosya uzantılarının korunduğundan emin olun.
- Windows sürümünüzün uyumlu olduğunu kontrol edin.
- Gerekli izinleri kontrol edin.
- Hata kayıtlarını inceleyin.

Daha ayrıntılı teknik bilgi için `Canavar` isimli proje raporunu inceleyin.

## 9. Projenin Hedefi

ALPAĞUT XDR'nin amacı, Türkiye'de geliştirilen yerli bir siber güvenlik platformu olarak uluslararası ölçekte rekabet edebilecek bir EDR/XDR çözümü oluşturmaktır.

**Hedeflenen platformlar:**
- TEKNOFEST Siber Güvenlik
- TÜBİTAK 2242
- Savunma Sanayii Başkanlığı
- Türkiye Siber Güvenlik Kümelenmesi

---

**ALPAĞUT XDR **

*Yerli Siber Savunma. Akıllı Koruma. Güvenli Gelecek.*
