# Veteriner Kliniği Randevu ve Hasta Takip Sistemi (Kaplan Veteriner Kliniği)

- **Öğrenci Numarası / Adı Soyadı:** B251210353 — Mustafa Emir Yılmaz
- **Ders Grubu:** 1.B *(Sakarya Üniversitesi — Web Programlama, 2026-2027 Güz Dönemi)*
- **GitHub Deposu:** https://github.com/MustafaEmirY/VeterinerKlinikSistemi

---

## 1. Proje Hakkında

**Kaplan Veteriner Kliniği Randevu ve Hasta Takip Sistemi**, **ASP.NET Core MVC (.NET 10 LTS)** kullanılarak geliştirilmiş kapsamlı bir veteriner kliniği yönetim, randevu ve hasta takip uygulamasıdır.

Sistem; veteriner kliniklerini ve sundukları hizmetleri (süre ve ücret bilgileriyle), veteriner hekimlerin uzmanlık alanları ile çalışma saatlerini, hayvan sahiplerinin evcil hayvanlarını (isteğe bağlı fotoğraf yüklemeli), aşı geçmişi ve yaklaşan doz takvimini, muayene notlarını ve çakışma kontrollü randevu süreçlerini tek bir çatı altında yönetir.

Uygulama bunlara ek olarak:
- **LINQ** tabanlı filtreleme ve gruplama yapan, entity yerine **DTO** döndüren **REST API** uçları sunar.
- Resmi **`ModelContextProtocol.AspNetCore`** SDK'sı ile geliştirilmiş, **kişisel token doğrulaması** ile korunan ve MVC/API ile **aynı ortak servis katmanını** kullanan bir **MCP (Model Context Protocol) sunucusu** içerir. Bu sayede yapay zekâ asistanları ve MCP istemcileri (MCP Inspector, VS Code, Claude Desktop vb.) kullanıcının kendi evcil hayvanının aşı takvimini, muayene geçmişini, boş randevu saatlerini sorgulayabilir ve doğrudan yeni randevu oluşturabilir.

---

## 2. Kullanılan Teknolojiler ve Mimari

| Katman / Alan | Teknoloji |
| --- | --- |
| Web Çatısı | ASP.NET Core MVC (.NET 10 LTS), C# |
| Veritabanı ve ORM | Microsoft SQL Server, Entity Framework Core 10 (Code First, Migration, LINQ) |
| Kimlik Doğrulama ve Yetkilendirme | ASP.NET Core Identity (3 Rol + IDOR Koruması), Özel `McpToken` Authentication Handler |
| Yapay Zekâ / MCP Entegrasyonu | `ModelContextProtocol.AspNetCore` (`2.4.0`, Streamable HTTP / Stateless) |
| Ön Yüz (Front-End) | Bootstrap 5, HTML5, CSS3, JavaScript, jQuery (canlı AJAX saat seçimi ve istemci doğrulaması) |

### Katmanlı ve Ortak Servis Mimarisi

Projedeki tüm iş kuralları (randevu çakışma hesabı, hizmet süresi kontrolü, klinik açılış/kapanış saatleri, hekim müsaitlik aralığı ve kullanıcı sahiplik/IDOR kontrolleri) `Services/` klasöründe **tek bir yerde** yazılmıştır:

- **MVC Controller'lar** (`Controllers/`)
- **REST API Controller'lar** (`Controllers/Api/`)
- **MCP Araçları** (`Mcp/VeterinerMcpTools.cs`)

Bu üç giriş noktası da doğrudan `ApplicationDbContext` yerine aynı ortak servis sınıflarını (`KlinikService`, `HizmetService`, `VeterinerService`, `EvcilHayvanService`, `AsiService`, `RandevuService`, `RaporService`, `AdminService`) çağırır.

### Roller ve Yetkilendirme Güvenliği

| Rol | Yetki Kapsamı |
| --- | --- |
| **Admin** | Klinik, hizmet, veteriner hekim, müsaitlik, evcil hayvan, aşı kaydı ve tüm randevular üzerinde tam CRUD; randevu onay/red; hizmet bazlı ciro raporları. |
| **Veteriner** | Kendi çalışma saatlerini (müsaitliklerini) yönetme, kendine atanmış randevuları onaylama/reddetme, tamamlanan randevulara muayene notu girme ve aşı kaydı oluşturma/düzenleme. |
| **Uye (Hayvan Sahibi)** | Kendi evcil hayvanlarını ekleme/düzenleme/silme, kendi hayvanlarının aşı takvimini ve muayene notlarını görüntüleme, çakışma kontrollü randevu oluşturma ve iptal etme. |

- **IDOR Koruması:** Bir üye adres çubuğundaki `id` değerini değiştirerek başka bir üyeye ait evcil hayvanı, aşı kaydını veya randevuyu görüntüleyemez, güncelleyemez veya silemez (`403 Forbidden` / `AccessDenied`).
- **Doğrulama:** Hem istemci tarafında (`jquery-validate` & `jquery-validation-unobtrusive`) hem de sunucu tarafında (`DataAnnotations` + `ModelState` + servis içi iş kuralı kontrolleri) tam doğrulama uygulanır.

---

## 3. Veritabanı Modeli (ER Diyagramı)

Veritabanı **EF Core Code First** yaklaşımı ile tasarlanmış ve migration dosyaları (`InitialCreate`, `IdentityKurulumu`) ile SQL Server üzerinde oluşturulmuştur.

```mermaid
erDiagram
    APPLICATION_USER {
        string Id PK
        string AdSoyad
        string Email
        string McpApiAnahtari UK
    }

    KLINIK {
        int Id PK
        string Ad
        string Adres
        string Telefon
        time AcilisSaati
        time KapanisSaati
    }

    HIZMET {
        int Id PK
        string Ad
        string Aciklama
        int SureDakika
        decimal Ucret
        int KlinikId FK
    }

    VETERINER {
        int Id PK
        string AdSoyad
        string UzmanlikAlanlari
        string Eposta
        string Telefon
        int KlinikId FK
        string KullaniciId FK
    }

    VETERINER_HIZMET {
        int VeterinerId PK,FK
        int HizmetId PK,FK
    }

    VETERINER_MUSAITLIK {
        int Id PK
        int VeterinerId FK
        int Gun
        time BaslangicSaati
        time BitisSaati
    }

    EVCIL_HAYVAN {
        int Id PK
        string Ad
        string Tur
        string Irk
        date DogumTarihi
        decimal Kilo
        string FotografYolu
        string SahipId FK
    }

    ASI_KAYDI {
        int Id PK
        int EvcilHayvanId FK
        string AsiAdi
        date YapildigiTarih
        date SonrakiDozTarihi
        string Notlar
    }

    RANDEVU {
        int Id PK
        int EvcilHayvanId FK
        int VeterinerId FK
        int HizmetId FK
        datetime BaslangicZamani
        int SureDakika
        decimal Ucret
        int Durum
        string MuayeneNotu
        datetime OlusturulmaTarihi
    }

    KLINIK ||--o{ HIZMET : "sunar"
    KLINIK ||--o{ VETERINER : "calistirir"
    APPLICATION_USER ||--o{ EVCIL_HAYVAN : "sahiptir"
    APPLICATION_USER |o--o{ VETERINER : "hesabi_bagli"
    VETERINER ||--o{ VETERINER_HIZMET : "verebilir"
    HIZMET ||--o{ VETERINER_HIZMET : "uygulanir"
    VETERINER ||--o{ VETERINER_MUSAITLIK : "calisma_saati"
    EVCIL_HAYVAN ||--o{ ASI_KAYDI : "asi_gecmisi"
    EVCIL_HAYVAN ||--o{ RANDEVU : "randevusu"
    VETERINER ||--o{ RANDEVU : "ilgilenir"
    HIZMET ||--o{ RANDEVU : "kapsar"
```

### Önemli Veritabanı Tasarım Kararları
- **Çoklu İlişki (Many-to-Many):** Bir veteriner hekim birden fazla hizmet verebilir, bir hizmet birden fazla hekim tarafından sunulabilir; bu ilişki birleşik anahtarlı (`VeterinerId`, `HizmetId`) `VeterinerHizmet` ara tablosu ile modellenmiştir.
- **Silme Davranışı (`DeleteBehavior.Restrict`):** SQL Server'da çoklu basamaklı silme yolu (*multiple cascade paths*) hatasını önlemek ve geçmiş randevu/finans kayıtlarını korumak amacıyla `Klinik → Hizmet`, `Klinik → Veteriner`, `ApplicationUser → EvcilHayvan` ve `Randevu` ilişkilerinde `Restrict` kullanılmıştır.
- **MCP API Anahtarı:** Her kullanıcı kaydında benzersiz indeksli (`IsUnique`) 32 karakterlik `McpApiAnahtari` üretilir.
- **Randevu Anlık Bilgileri:** Randevu oluşturulduğu andaki `SureDakika` ve `Ucret` alanları `Randevu` tablosunda ayrıca saklanır; böylece hizmet fiyatı sonradan değişse bile geçmiş ciro raporları bozulmaz.

---

## 4. REST API Uçları ve Örnek İstek / Cevaplar

Tüm REST API uçları entity yerine **DTO** döndürür, yetkisiz erişimde login sayfasına yönlendirmek (`302`) yerine doğrudan **`401 Unauthorized`** / **`403 Forbidden`** HTTP durum kodlarını kullanır.

| Metot | Uç Nokta (Endpoint) | Yetki | Açıklama | Durum Kodları |
| --- | --- | --- | --- | --- |
| `GET` | `/api/veterinerler?klinikId=&uzmanlik=` | Herkese açık | Tüm veteriner hekimleri listeler; klinik ve uzmanlık alanına göre LINQ ile filtreler. | `200` |
| `GET` | `/api/veterinerler/{id}` | Herkese açık | Tek bir veteriner hekimin hizmet ve müsaitlik detaylarını DTO olarak döndürür. | `200`, `404` |
| `GET` | `/api/randevular/uygun-saatler?hizmetId=&tarih=` | Herkese açık | Seçilen hizmet ve tarih (`yyyy-MM-dd`) için çakışma hesabı yapılmış uygun hekim ve boş saatleri döndürür. *(Randevu oluşturma formundaki jQuery canlı saat seçicisi bu ucu kullanır.)* | `200`, `400`, `404` |
| `GET` | `/api/randevular/{id}` | Giriş yapmış kullanıcı (IDOR korumalı) | Randevu detayını döndürür. Üye yalnızca kendi randevusunu, hekim kendi randevusunu görebilir. | `200`, `401`, `403`, `404` |
| `POST` | `/api/randevular` | `Admin`, `Uye` | Çakışma ve müsaitlik kontrolü yaparak `Bekliyor` durumunda yeni randevu oluşturur. | `201`, `400`, `401`, `403` |
| `GET` | `/api/evcilhayvanlar/{id}/asilar` | Giriş yapmış kullanıcı (IDOR korumalı) | Evcil hayvanın geçmiş ve yaklaşan aşı takvimini döndürür. | `200`, `401`, `403`, `404` |
| `GET` | `/api/raporlar/ciro?baslangic=&bitis=&klinikId=` | `Admin` | LINQ `Where` / `GroupBy` / `Sum` ile hizmet türüne göre randevu sayısı ve ciro raporu döndürür. *(Admin Ciro Raporu ekranı bu ucu AJAX ile tüketir.)* | `200`, `400`, `401`, `403` |

### Örnek 1 — Uygun Hekim ve Boş Saatleri Sorgulama

**İstek:**
```http
GET /api/randevular/uygun-saatler?hizmetId=1&tarih=2026-12-01 HTTP/1.1
Host: localhost:5117
```

**Cevap (`200 OK`):**
```json
[
  {
    "veterinerId": 2,
    "veterinerAdSoyad": "Vet. Hek. Kerem Demir",
    "uzmanlikAlanlari": "Egzotik Hayvan, Dermatoloji, Dahiliye",
    "klinikAdi": "Kaplan Veteriner Kliniği",
    "uygunSaatler": ["10:00", "10:30", "11:00", "11:30", "12:00", "12:30", "13:00", "13:30", "14:00", "14:30", "15:00", "15:30", "16:00", "16:30", "17:00", "17:30", "18:00", "18:30"]
  },
  {
    "veterinerId": 1,
    "veterinerAdSoyad": "Vet. Hek. Selin Arslan",
    "uzmanlikAlanlari": "Küçük Hayvan, Cerrahi",
    "klinikAdi": "Kaplan Veteriner Kliniği",
    "uygunSaatler": ["09:00", "09:30", "10:00", "10:30", "11:00", "11:30", "12:00", "12:30", "13:00", "13:30", "14:00", "14:30", "15:00", "15:30", "16:00", "16:30"]
  }
]
```

### Örnek 2 — Yeni Randevu Oluşturma

**İstek:**
```http
POST /api/randevular HTTP/1.1
Host: localhost:5117
Content-Type: application/json

{
  "evcilHayvanId": 1,
  "hizmetId": 1,
  "veterinerId": 1,
  "baslangicZamani": "2026-12-01T10:30:00"
}
```

**Cevap (`201 Created`):**
```json
{
  "id": 7,
  "evcilHayvanId": 1,
  "evcilHayvanAdi": "Pamuk",
  "hizmetId": 1,
  "hizmetAdi": "Genel Muayene",
  "veterinerId": 1,
  "veterinerAdi": "Vet. Hek. Selin Arslan",
  "baslangicZamani": "2026-12-01T10:30:00",
  "sureDakika": 30,
  "ucret": 450.00,
  "durum": "Bekliyor",
  "muayeneNotu": null
}
```

### Örnek 3 — Hizmet Bazlı Randevu ve Ciro Raporu (`Admin`)

**İstek:**
```http
GET /api/raporlar/ciro?baslangic=2026-01-01&bitis=2026-12-31 HTTP/1.1
Host: localhost:5117
```

**Cevap (`200 OK`):**
```json
{
  "baslangicTarihi": "2026-01-01",
  "bitisTarihi": "2026-12-31",
  "genelRandevuSayisi": 1,
  "genelCiro": 450.00,
  "hizmetBazliRapor": [
    {
      "hizmetId": 1,
      "hizmetAdi": "Genel Muayene",
      "klinikAdi": "Kaplan Veteriner Kliniği",
      "toplamRandevuSayisi": 1,
      "onayliVeyaTamamlananSayisi": 1,
      "bekleyenSayisi": 0,
      "toplamCiro": 450.00
    }
  ]
}
```

---

## 5. Yapay Zekâ Entegrasyonu — MCP (Model Context Protocol) Sunucusu

Uygulama, resmi **`ModelContextProtocol.AspNetCore` (`2.4.0`)** paketi ile **Streamable HTTP (`Stateless = true`)** üzerinden **`/mcp`** uç noktasında bir MCP sunucusu sunar.

### Yetkilendirme ve Veri İzolasyonu
- `/mcp` uç noktası özel **`McpTokenAuthenticationHandler`** (`Authentication/McpTokenAuthenticationHandler.cs`) ile korunmaktadır.
- İstemciler, kullanıcının **Profilim** (`/Account/Profil`) sayfasından kopyaladığı kişisel `McpApiAnahtari` değerini **`Authorization: Bearer <anahtar>`** (veya `X-Api-Key: <anahtar>`) başlığı ile gönderir.
- Anahtar eksik veya geçersizse **`401 Unauthorized`** JSON yanıtı döner.
- Tüm araçlar aktif kullanıcı kimliğini `IHttpContextAccessor` üzerinden alır ve ortak servis katmanına geçirir; böylece **her kullanıcı yalnızca kendi evcil hayvanlarına ait aşı, muayene ve randevu verilerine erişebilir**.

### Sunulan MCP Araçları (4 Araç)

| Araç Adı | Tür | Parametreler | Kullandığı Ortak Servis | Açıklama |
| --- | --- | --- | --- | --- |
| `uygun_saatler` | Okuma | `hizmetId`, `tarih` (`yyyy-MM-dd`) | `HizmetService`, `RandevuService` | Seçilen hizmet ve tarih için uygun veteriner hekimleri ve boş saat aralıklarını listeler. |
| `asi_takvimi` | Okuma | `hayvanAdi` | `AsiService` | Yalnızca token sahibine ait evcil hayvanın geçmiş aşılarını ve yaklaşan doz tarihlerini döndürür. |
| `randevu_olustur` | **Yazma** | `hayvanAdi`, `hizmetId`, `veterinerId`, `tarih`, `saat` | `EvcilHayvanService`, `RandevuService` | Token sahibine ait evcil hayvan için çakışma, klinik saati ve müsaitlik kontrolü yaparak `Bekliyor` durumunda randevu oluşturur; çakışma varsa nedenini açıklar. |
| `muayene_gecmisi` | Okuma | `hayvanAdi` | `RandevuService` | Yalnızca token sahibine ait evcil hayvanın tamamlanmış muayenelerini ve veteriner hekim muayene notlarını döndürür. |

### MCP Inspector Test Ekran Görüntüleri

#### 1. `asi_takvimi` Aracı Çağrısı (`Pamuk`)
4 MCP aracının listelendiği, `asi_takvimi` aracının `hayvanAdi: "Pamuk"` parametresiyle çağrıldığı ve `POST http://localhost:5117/mcp` isteğinin `200 OK` ile pamuk'un geçmiş/yaklaşan aşılarını döndürdüğü MCP Inspector çıktısı:

![MCP Inspector - asi_takvimi Aracı](docs/screenshots/mcp-asi-takvimi.jpg)

#### 2. `randevu_olustur` Yazma Aracı Çağrısı (`Pamuk`)
Yazma aracı olan `randevu_olustur` ile `2026-12-01 10:30` için `Bekliyor` durumunda yeni randevu oluşturulmasının MCP Inspector çıktısı:

![MCP Inspector - randevu_olustur Yazma Aracı](docs/screenshots/mcp-randevu-olustur.png)

---

## 6. Uygulama Ekran Görüntüleri

### Ana Sayfa ve Klinik Hizmetleri
![Ana Sayfa](docs/screenshots/ana-sayfa.jpg)

### Yeni Randevu Oluşturma ve REST API Destekli Canlı Saat Seçimi
![Yeni Randevu Oluşturma](docs/screenshots/randevu-olustur.png)

### Hayvan Sahibi — Evcil Hayvanlarım
![Evcil Hayvanlarım](docs/screenshots/evcil-hayvanlar.png)

### Admin Paneli
![Admin Paneli](docs/screenshots/admin-paneli.jpg)

### Hizmet Bazlı Randevu ve Ciro Raporu (REST API + LINQ)
![Hizmet Bazlı Randevu ve Ciro Raporu](docs/screenshots/ciro-raporu.png)

---

## 7. Kurulum ve Çalıştırma

### Gereksinimler
- .NET 10 SDK
- Microsoft SQL Server (veya LocalDB / SQL Express)
- *(İsteğe bağlı, MCP Inspector testi için)* Node.js LTS

### Adımlar
1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/MustafaEmirY/VeterinerKlinikSistemi.git
   cd VeterinerKlinikSistemi
   ```
2. `appsettings.json` içindeki `ConnectionStrings:DefaultConnection` değerini kendi yerel SQL Server örneğinize göre düzenleyin. *(Bağlantı dizesi Windows Authentication — `Trusted_Connection=True` — kullandığı için depoda hiçbir veritabanı parolası bulunmamaktadır.)*
3. Veritabanını oluşturun ve uygulamayı başlatın (`DbInitializer`, ilk çalıştırmada migration'ları ve örnek verileri otomatik olarak yükler):
   ```bash
   dotnet ef database update
   dotnet run
   ```
4. Tarayıcıdan `http://localhost:5117` adresine gidin.
5. MCP sunucusunu görsel olarak test etmek için ayrı bir terminalde MCP Inspector'ı çalıştırın ve `Streamable HTTP` → `http://localhost:5117/mcp` adresine profilinizdeki kişisel anahtarla (`Authorization: Bearer <anahtar>`) bağlanın:
   ```bash
   npx @modelcontextprotocol/inspector
   ```

### Yerel Geliştirme Test Hesapları (`DbInitializer`)

| Rol | E-posta | Şifre |
| --- | --- | --- |
| **Admin** | `b251210353@sakarya.edu.tr` | `sau` |
| **Veteriner Hekim 1** | `dr.selin@kaplanvet.com` | `vet123` |
| **Veteriner Hekim 2** | `dr.kerem@kaplanvet.com` | `vet123` |
| **Üye (Hayvan Sahibi)** | `ayse@ornek.com` | `uye123` |
