<div align="center">

# Chelebi

### Location-Based Travel & Hidden-Route Exploration Mobile App

🇬🇧 **English** | [🇹🇷 Türkçe](README.tr.md)

[![Status](https://img.shields.io/badge/Source_Code-Private-1f2937?style=for-the-badge&logo=github)](https://github.com/MEmretoprak)
[![Android](https://img.shields.io/badge/Android-Java_17-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![OpenStreetMap](https://img.shields.io/badge/OSMDroid-OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://github.com/osmdroid/osmdroid)

</div>

---

> [!NOTE]
> **Showcase Repository:** The source code for **Chelebi** is hosted in a private repository. This public repository provides an overview of the application's architecture, mobile screens, cloud data model, and features.

---

## Overview

**Chelebi** is a native Android mobile application designed for travelers and outdoor explorers to discover, map, share, and review hidden travel spots and routes.

Built with **Java**, **OSMDroid (OpenStreetMap)**, **Google Play Services Location**, and **Firebase (Authentication & Cloud Firestore)**, the app enables community-driven spot discovery with interactive maps, category filters, safety & difficulty metadata, cloud photo uploads, favorites, turn-by-turn navigation launch, and a dedicated admin moderation panel.

---

## Key Features

### Interactive Map & Location Discovery
- **OpenStreetMap Integration (`OSMDroid`):** Smooth interactive map displaying community-added spots with color-coded category markers.
- **Live GPS Tracking:** Uses Google Play Services Fused Location Provider to locate the user on the map and calculate distances (`DistanceCalculator`).
- **Category Filtering:** Browse spots via the dashboard or dynamically filter pins directly on the map.
- **One-Tap Navigation:** Launch external turn-by-turn GPS navigation directly from spot details or saved favorites.

### Crowd-Sourced Spot Management
- **Add & Edit Spots:** Pin new locations with GPS coordinates, title, description, category, **difficulty rating**, and **danger warning flag**.
- **Camera & Gallery Photo Upload:** Capture photos via camera (`FileProvider`) or pick from gallery, automatically uploaded to cloud hosting (`ImgBBUploader`) and rendered smoothly with **Glide**.
- **My Spots:** View, manage, and edit user-contributed locations.

### Community Engagement & Profiles
- **Ratings & Reviews:** Rate spots from **1 to 5 stars**, post community comments, and view aggregated average ratings and review counts.
- **Favorites:** Bookmark spots for quick access and direct navigation from `FavoritesActivity` and `ProfileActivity`.
- **User Profiles:** Displays account info, user role, registration date, personal stats, and saved favorites.

### Moderation & Admin Panel
- **User Reporting Workflow:** Community members can flag unsafe, inaccurate, or inappropriate spots with a reason and description.
- **Role-Protected Admin Dashboard (`AdminActivity`):** Live statistics plus tabbed management to inspect, edit, or delete spots and **approve/reject** pending user reports.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Android["Native Android App (Java 17 + ViewBinding)"]
        UI["12 Activities (Map, Spots, Profile, Admin)"]
        Map["OSMDroid Map + GPS Location"]
        Media["Camera / Gallery + Glide"]
        Utils["FirebaseHelper, DistanceCalculator, InputValidator"]
    end

    subgraph Cloud["Cloud Services"]
        Auth["Firebase Authentication"]
        Firestore[("Cloud Firestore")]
        ImgBB["ImgBB Image Hosting"]
    end

    UI --> Map
    UI --> Media
    UI --> Utils
    Utils --> Auth
    Utils --> Firestore
    Media --> ImgBB
```

---

## Cloud Data Model (Firestore)

| Collection / Model | Key Fields | Purpose |
| :--- | :--- | :--- |
| **`User`** | `email`, `displayName`, `role`, `createdAt` | Account metadata & role-based authorization (`user` / `admin`) |
| **`Spot`** | `name`, `description`, `category`, `latitude`, `longitude`, `difficulty`, `isDangerous`, `imageUrl`, `addedBy`, `createdAt` | Geo-tagged travel spots with safety & difficulty attributes |
| **`Rating`** | `spotId`, `userId`, `userName`, `rating` (1–5), `comment`, `createdAt` | Community star ratings and written reviews |
| **`Favorite`** | `userId`, `spotId`, metadata | Per-user bookmarked spots for quick navigation |
| **`Report`** | `spotId`, `spotName`, `userId`, `reason`, `description`, `status` (`pending` / `approved` / `rejected`), `createdAt` | Community moderation queue managed in the Admin panel |

---

## App Screens

| Flow | Activities |
| :--- | :--- |
| **Onboarding & Auth** | `WelcomeActivity`, `LoginActivity`, `RegisterActivity` |
| **Discovery & Map** | `DashboardActivity`, `MainActivity` (Interactive OSM Map) |
| **Spot Lifecycle** | `AddSpotActivity`, `EditSpotActivity`, `SpotDetailActivity`, `MySpotsActivity` |
| **Personalization** | `ProfileActivity`, `FavoritesActivity` |
| **Administration** | `AdminActivity` (Statistics, Spot Management, Report Moderation) |

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Language & Platform** | Java 17, Android SDK (Min SDK 24 / Target SDK 34) |
| **UI & Architecture** | XML Layouts, ViewBinding, Material Components, RecyclerView Adapters |
| **Maps & Geolocation** | OSMDroid (`6.1.20`), Google Play Services Location (`21.2.0`) |
| **Backend & Database** | Firebase Authentication, Cloud Firestore (Firebase BOM `33.0.0`) |
| **Media Handling** | AndroidX FileProvider, ImgBB Cloud Upload, Glide (`4.16.0`) |

---

## Contact & Demo

Interested in a technical walkthrough or demo? Feel free to connect via [GitHub (@MEmretoprak)](https://github.com/MEmretoprak).
