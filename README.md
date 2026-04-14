# PVC Ultra Web

Python merkezli, mobil uyumlu, giriş ekranlı PVC pencere tasarım / fiyat / metraj / hakediş uygulaması.

## Özellikler
- Kullanıcı adı + şifre ile giriş
- Marka bazlı fiyat listesi
- Proje bazlı pencere kayıtları
- Canlı SVG pencere önizleme
- Sağ/sol açılım, vasistas, çift kanat, sürme, sabit gibi tipler
- Metraj, maliyet, KDV ve hakediş hesabı
- FastAPI ile tek uygulama içinde HTML servis etme
- SQLite ile hızlı başlangıç

## Kurulum
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```

Tarayıcıda aç:
`http://127.0.0.1:8000`

## İlk giriş
- Kullanıcı adı: `admin`
- Şifre: `admin123`

İlk girişten sonra şifreyi değiştirmen gerekir.

## Mimari
- Backend: FastAPI
- Template: Jinja2
- Veritabanı: SQLite
- Çizim: Tarayıcı tarafında SVG
- Kimlik doğrulama: İmzalı oturum çerezi

## Sonraki adımlar
- Çoklu şirket / bayi yapısı
- Rol bazlı yetki
- PDF teklif ve hakediş çıktısı
- Excel içe / dışa aktarım
- Dosya yükleme
- PostgreSQL geçişi
- Bulut dağıtım


## Ultra Pack farkları
Bu paket, starter sürüme ek olarak:
- Güçlü 2D teknik önizleme
- 3D sunum görünümü (SVG tabanlı pseudo-3D)
- Sol / sağ ayrı vasistas işaretleme
- Alt kayıt yüksekliği ayarı
- Üst kayıt yüksekliği ayarı
- Profil rengi ve cam tonu seçimi

Not:
Bu 3D görünüm gerçek CAD modeli değildir; tarayıcı içinde hızlı müşteri sunumu için oluşturulmuş görsel 3D önizlemedir.
