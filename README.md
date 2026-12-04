# Para Savaşı

Kişisel harcama takibi için tarayıcıda çalışan, banka hesap hareketlerini CSV/TXT olarak içe aktaran uygulama.

## GitHub Pages ile yayınlama

1. Bu klasördeki dosyaları GitHub deposunun **kök dizinine** yükle.
2. GitHub deposunda **Settings → Pages** bölümüne gir.
3. **Deploy from a branch** seç.
4. Branch olarak `main`, klasör olarak `/ (root)` seçip kaydet.
5. GitHub Pages bağlantısı hazır olduğunda HTTPS üzerinden aç.

## Telefona uygulama gibi ekleme

- **Android (Chrome):** Yayınlanan HTTPS adresini aç → tarayıcı menüsü → **Uygulamayı yükle** veya **Ana ekrana ekle**.
- **iPhone (Safari):** Yayınlanan HTTPS adresini aç → Paylaş → **Ana Ekrana Ekle**.

PWA kurulumunda uygulama adı ve simgesi bu paketteki manifest ve ikonlardan gelir. İlk açılışta çevrimdışı dosyalar önbelleğe alınır; ilk yükleme için internet gerekir.

## Veriler ve gizlilik

- İşlem verileri bu tarayıcıdaki `localStorage` alanında saklanır.
- Uygulama, banka hesabına bağlanmaz ve banka API'si kullanmaz.
- CSV/TXT dosyasını kullanıcı kendisi içe aktarır.
- Ayarlar bölümünden JSON yedeği alınabilir ve geri yüklenebilir.
- Kodda isteğe bağlı yapay zekâ sınıflandırma yolu bulunur. Bu özellik kullanılırsa işletme adları ve ortalama tutarlar harici AI hizmetine gönderilebilir; kullanmadan önce bu davranışın farkında ol.

## Önemli

Bu paket, yüklediğin HTML'nin mevcut hesaplama ve arayüz kodunu koruyarak yalnızca PWA dosyaları, ikonlar, başlık logosu ve servis çalışanı kaydı eklenerek hazırlandı. Yayına almadan önce kendi banka CSV örneklerinle içe aktarma, yedek alma/geri yükleme ve farklı telefonlarda kurulum testleri yap.
