<div align="center">

<img src="docs/banner.png" alt="Se7ty (صحّتي) — find the right doctor and book in a few taps" width="100%" />

<br />

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-FFCA28?logo=firebase&logoColor=black)
![Arabic](https://img.shields.io/badge/UI-Arabic%20%C2%B7%20RTL-0B8FAC)
![Roles](https://img.shields.io/badge/roles-patient%20%26%20doctor-6366F1)

**An Arabic-first healthcare booking app with two roles in one app.**
Doctors build a full profile so patients can find them; patients browse by specialty, search by name, see who is top-rated and book an appointment.

[Case study](https://abdelrahman-khaled-dev.vercel.app/sehhaty) ·
[Features](#-features) ·
[Screenshots](#-screenshots) ·
[How it works](#-how-it-works) ·
[Getting started](#-getting-started)

</div>

---

## ✨ Features

| | Feature | Details |
|:--:|---|---|
| 🩺 | **Two roles** | Patients and doctors sign up separately and land in their own flow. |
| ⭐ | **Top-rated first** | Home lists doctors ordered by rating, straight from Firestore. |
| 🗂️ | **Browse by specialty** | 11 specialties, from general surgery to dermatology, each opening a filtered list. |
| 🔎 | **Search by name** | A prefix query on the doctor's name returns results as you type. |
| 👨‍⚕️ | **Doctor profile** | Photo, specialty, bio, address, two phone numbers and working hours. |
| 📅 | **Booking** | Date and time pickers plus a short description of the case. |
| 🌐 | **Arabic-first** | The whole interface is right-to-left Arabic (easy_localization). |

## 📱 Screenshots

<div align="center">

| Home | Doctor profile | Appointment | Booking form |
|:--:|:--:|:--:|:--:|
| <img src="docs/screenshots/sehv_0.webp" width="190" alt="Home: doctor search, specialty cards and top-rated doctors" /> | <img src="docs/screenshots/sehv_1.webp" width="190" alt="Doctor profile: specialty, rating, bio, working hours and contact" /> | <img src="docs/screenshots/sehv_2.webp" width="190" alt="A booked appointment with date, time, place and a cancel button" /> | <img src="docs/screenshots/sehv_3.webp" width="190" alt="Booking form: patient, case description, date and time" /> |

<sub>Patient names and phone numbers are removed from these screenshots.</sub>

</div>

## ⚙️ How it works

```mermaid
flowchart LR
    S([Sign up]) --> R{Role?}
    R -->|Doctor| D1[Upload photo<br/>Cloudinary] --> D2[Specialty, bio,<br/>address, phones] --> D3[Working hours] --> D4[(doctor)]
    R -->|Patient| P1[Home: top-rated<br/>+ 11 specialties] --> P2[Search by name] --> P3[Doctor profile] --> P4[Book: date, time,<br/>case description] --> P5[(appointment)]
    D4 -. appears in .-> P1
```

| Screen | Firestore query |
|---|---|
| Top-rated on Home | `doctor.orderBy('rating', descending: true)` |
| Specialty list | `doctor.where('specialization', isEqualTo: …)` |
| Search by name | `doctor.orderBy('name').startAt([q]).endAt([q + ''])` |

Collections: `doctor`, `patient`, `appointment`.

## 🧱 Tech stack

| Area | Tools |
|---|---|
| App | Flutter, Dart, Cubit (flutter_bloc), go_router |
| Backend | Firebase Authentication, Cloud Firestore |
| Media | image_picker + Cloudinary (unsigned upload preset) |
| UI | easy_localization (Arabic, RTL), flutter_svg, Lottie, google_nav_bar, smooth_page_indicator |

```text
lib/
├── core/        routes, theme, colors, Firebase + local services, shared widgets
└── features/
    ├── intro/       splash, onboarding, welcome (choose role)
    ├── auth/        login, register, doctor registration (profile completion)
    ├── doctor/      doctor profile
    └── patient/
        ├── home/          top-rated, specialties, search
        ├── search/        search by name
        ├── booking/       booking form
        ├── appointments/  appointments tab
        ├── profile/       patient profile
        └── main/          bottom navigation
```

## 🚀 Getting started

```bash
git clone https://github.com/abdelrahmankhaled0/se7ty.git
cd se7ty
flutter pub get
flutter run
```

- Firebase is configured through `lib/firebase_options.dart`. To use your own project, run `flutterfire configure`.
- Doctor photos are uploaded with a Cloudinary **unsigned** preset set in `lib/core/helpers/image_uploder.dart` — change `cloudName` and `presetName` to your own.

## 👤 Author

**Abdelrahman Khaled** — Flutter Developer ·
[Portfolio](https://abdelrahman-khaled-dev.vercel.app) ·
[LinkedIn](https://www.linkedin.com/in/3bdelra7man-khaled) ·
[GitHub](https://github.com/abdelrahmankhaled0)
