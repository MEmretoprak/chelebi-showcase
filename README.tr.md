<div align="center">

# Chelebi

### Konum Tabanlı Seyahat ve Gizli Rota Keşif Mobil Uygulaması

[🇬🇧 English](README.md) | 🇹🇷 **Türkçe**

[![Durum](https://img.shields.io/badge/Kaynak_Kod-Private-1f2937?style=for-the-badge&logo=github)](https://github.com/MEmretoprak)
[![Android](https://img.shields.io/badge/Android-Java_17-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![OpenStreetMap](https://img.shields.io/badge/OSMDroid-OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://github.com/osmdroid/osmdroid)

</div>

---

> [!NOTE]
> **Vitrin (Showcase) Reposu:** **Chelebi** projesinin kaynak kodları gizli (private) bir repoda yer almaktadır. Bu herkese açık repo; uygulamanın mimarisini, ekran akışlarını, bulut veri modelini ve temel özelliklerini belgelemek amacıyla oluşturulmuştur.

---

## Proje Özeti

**Chelebi**, gezginlerin ve doğa/keşif tutkunlarının az bilinen seyahat noktalarını ve gizli rotaları harita üzerinde keşfetmesini, paylaşmasını ve değerlendirmesini sağlayan yerel (native) bir Android mobil uygulamasıdır.

**Java**, **OSMDroid (OpenStreetMap)**, **Google Play Services Location** ve **Firebase (Authentication & Cloud Firestore)** ile geliştirilen uygulama; etkileşimli harita görünümü, kategori filtreleme, zorluk ve güvenlik uyarıları, bulut fotoğraf yükleme, favoriler, tek dokunuşla navigasyon ve yönetici moderasyon paneli sunar.

---

## Temel Özellikler

### Etkileşimli Harita ve Konum Keşfi
- **OpenStreetMap Entegrasyonu (`OSMDroid`):** Topluluk tarafından eklenen noktaları kategoriye göre renklendirilmiş işaretçilerle haritada görüntüleme.
- **Canlı GPS Konum Takibi:** Google Play Services Location ile kullanıcının güncel konumunu gösterme ve mesafe hesaplama (`DistanceCalculator`).
- **Kategori Filtreleme:** Dashboard üzerinden hızlı kategori seçimi ve harita üzerinde anlık filtreleme.
- **Tek Dokunuşla Navigasyon:** Nokta detayından veya favoriler listesinden doğrudan yol tarifi/navigasyon başlatma.

### Topluluk Odaklı Nokta Yönetimi
- **Yeni Nokta Ekleme ve Düzenleme:** GPS koordinatı, başlık, açıklama, kategori, **zorluk seviyesi** ve **tehlikeli bölge işareti** ile keşif noktası paylaşımı.
- **Kamera ve Galeri Fotoğraf Yükleme:** `FileProvider` ile kamera çekimi veya galeriden seçim, bulut görsel yükleme (`ImgBBUploader`) ve **Glide** ile hızlı görsel önbellekleme.
- **Noktalarım:** Kullanıcının kendi eklediği noktaları görüntüleme ve güncelleme.

### Topluluk Etkileşimi ve Profil
- **Puanlama ve Yorumlar:** Noktalara **1–5 yıldız** verme, yorum yazma, ortalama puan ve yorum sayısı istatistiklerini görüntüleme.
- **Favoriler:** Beğenilen rotaları kaydetme ve `FavoritesActivity` / `ProfileActivity` üzerinden hızlı erişim.
- **Kullanıcı Profili:** Hesap bilgileri, rol bilgisi, kayıt tarihi, kullanıcı istatistikleri ve favori listesi.

### Moderasyon ve Yönetici Paneli
- **Şikayet / Bildirim Akışı:** Hatalı, güvensiz veya uygunsuz noktaları sebep ve açıklama belirterek bildirme.
- **Rol Korumalı Yönetici Paneli (`AdminActivity`):** Canlı istatistikler, tüm noktaları düzenleme/silme ve bekleyen bildirimleri **onaylama/reddetme** sekmesi.

---

## Sistem Mimarisi

```mermaid
flowchart LR
    subgraph Android["Native Android Uygulaması (Java 17 + ViewBinding)"]
        UI["12 Activity (Harita, Noktalar, Profil, Admin)"]
        Map["OSMDroid Harita + GPS Konum"]
        Media["Kamera / Galeri + Glide"]
        Utils["FirebaseHelper, DistanceCalculator, InputValidator"]
    end

    subgraph Cloud["Bulut Servisleri"]
        Auth["Firebase Authentication"]
        Firestore[("Cloud Firestore")]
        ImgBB["ImgBB Görsel Barındırma"]
    end

    UI --> Map
    UI --> Media
    UI --> Utils
    Utils --> Auth
    Utils --> Firestore
    Media --> ImgBB
```

---

## Bulut Veri Modeli (Firestore)

| Koleksiyon / Model | Temel Alanlar | Görev |
| :--- | :--- | :--- |
| **`User`** | `email`, `displayName`, `role`, `createdAt` | Hesap bilgileri ve rol bazlı yetkilendirme (`user` / `admin`) |
| **`Spot`** | `name`, `description`, `category`, `latitude`, `longitude`, `difficulty`, `isDangerous`, `imageUrl`, `addedBy`, `createdAt` | Konum, zorluk ve güvenlik bilgisi taşıyan keşif noktaları |
| **`Rating`** | `spotId`, `userId`, `userName`, `rating` (1–5), `comment`, `createdAt` | Topluluk puanlamaları ve yorumları |
| **`Favorite`** | `userId`, `spotId`, özet bilgiler | Hızlı navigasyon için kullanıcı favorileri |
| **`Report`** | `spotId`, `spotName`, `userId`, `reason`, `description`, `status` (`pending` / `approved` / `rejected`), `createdAt` | Admin panelinden yönetilen moderasyon bildirimleri |

---

## Uygulama Ekranları

| Akış | Activity'ler |
| :--- | :--- |
| **Karşılama & Giriş** | `WelcomeActivity`, `LoginActivity`, `RegisterActivity` |
| **Keşif & Harita** | `DashboardActivity`, `MainActivity` (Etkileşimli OSM Haritası) |
| **Nokta Yönetimi** | `AddSpotActivity`, `EditSpotActivity`, `SpotDetailActivity`, `MySpotsActivity` |
| **Kişiselleştirme** | `ProfileActivity`, `FavoritesActivity` |
| **Yönetim & Moderasyon** | `AdminActivity` (İstatistikler, Nokta Yönetimi, Şikayet İnceleme) |

---

## Teknoloji Yığını

| Kategori | Teknolojiler |
| :--- | :--- |
| **Dil ve Platform** | Java 17, Android SDK (Min SDK 24 / Target SDK 34) |
| **Arayüz ve Mimari** | XML Layout, ViewBinding, Material Components, RecyclerView Adapter'ları |
| **Harita ve Konum** | OSMDroid (`6.1.20`), Google Play Services Location (`21.2.0`) |
| **Backend ve Veritabanı** | Firebase Authentication, Cloud Firestore (Firebase BOM `33.0.0`) |
| **Medya Yönetimi** | AndroidX FileProvider, ImgBB Bulut Yükleme, Glide (`4.16.0`) |

---

## İletişim ve Demo

Teknik inceleme veya demo talebi için [GitHub (@MEmretoprak)](https://github.com/MEmretoprak) üzerinden iletişime geçebilirsiniz.
