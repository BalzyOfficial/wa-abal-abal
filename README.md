<div align="center">

<img src="icon/ic_launcher.png" width="120" alt="Logo Nexa">

# 💬 Nexa

### Ngobrol tanpa batas

Aplikasi chat Android dengan pesan, status, telepon, dan video call.

![Flutter](https://img.shields.io/badge/Flutter-3.27.4-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/FCM-Notifikasi-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Android](https://img.shields.io/badge/Android-6.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)

[**📥 Unduh APK**](../../actions) · [**🐞 Lapor Bug**](../../issues)

</div>

---

## 📱 Tampilan

<div align="center">
<img src="assets/1-beranda.png" width="24%" alt="Beranda">
<img src="assets/2-chat.png" width="24%" alt="Ruang chat">
<img src="assets/3-video-call.png" width="24%" alt="Video call">
<img src="assets/4-status.png" width="24%" alt="Status">
<br><sub>Mockup berdasarkan kode UI, dengan data contoh.</sub>
</div>

## ✨ Fitur

| | Fitur | Keterangan |
|---|---|---|
| 💬 | **Chat** | Pribadi dan grup, edit & teruskan pesan |
| 📞 | **Panggilan** | Suara dan video (WebRTC) |
| 🟢 | **Status** | Lengkap dengan daftar penonton dan komentar |
| 🎙️ | **Media** | Pesan suara, foto, video, dokumen |
| 🎨 | **Kreatif** | Editor foto dan stiker |
| 👁️ | **Sekali lihat** | Media yang hanya bisa dibuka sekali |
| 🔐 | **Keamanan** | Kunci sidik jari/PIN dan anti-screenshot |
| 🙈 | **Privasi** | Atur centang biru, terakhir dilihat, dan blokir |
| 🌈 | **Tampilan** | Tema, warna utama, dan gaya chat |

## 🏗️ Arsitektur

```mermaid
flowchart LR
    A[📱 Nexa] <--> S[(Supabase<br>Auth · DB · Storage)]
    S -->|Webhook| P[Edge Function push]
    P --> F[FCM]
    F -->|Notifikasi| A
    A <-.->|WebRTC / TURN| B[📱 Teman]
```

## 📦 Instalasi

Buka tab [**Actions**](../../actions), pilih build terbaru yang sukses, lalu unduh:

| Artifact | Untuk |
|---|---|
| `apk-arm64` | HP modern (64-bit) |
| `apk-hp-lama-32bit` | HP lama (32-bit) |

> Perlu login GitHub. Ekstrak zip-nya, lalu pasang APK di HP.

## 🚀 Build Sendiri

Source code ada di dalam file `.zip` di root repo. Workflow otomatis memakai zip dengan versi tertinggi.

1. **Supabase**: buat project, jalankan `supabase/schema.sql`, lalu matikan *Confirm email*.
2. **Firebase**: tambahkan app Android dengan package `com.chatwa.app`.
3. **Ganti konfigurasi** di `.github/workflows/build.yml` (`REF`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `API_KEY`, `APP_ID`, `SENDER_ID`, `PROJECT_ID`) dengan milikmu.
4. **Isi GitHub Secrets** (tabel di bawah).
5. **Buat Database Webhook** pada tabel `docs` (Insert & Update) ke Edge Function `push`, dengan header `x-secret`.
6. **Push**, atau jalankan workflow secara manual.

<details>
<summary><b>🔑 Daftar GitHub Secrets</b></summary>

| Secret | Fungsi |
|---|---|
| `SUPABASE_ACCESS_TOKEN` | Deploy Edge Function |
| `FCM_SERVICE_ACCOUNT` | JSON service account Firebase |
| `WEBHOOK_SECRET` | Teks acak panjang untuk webhook |
| `ANDROID_KEYSTORE` | Keystore (base64) agar tanda tangan APK tetap |
| `TURN_URL`, `TURN_USER`, `TURN_PASS` | Opsional, untuk server TURN |

</details>

> ⚠️ Jangan pernah commit service account, token, atau keystore.

## 🤝 Kontribusi

Fork → buat branch → commit → Pull Request. Ide dan laporan bug sangat diterima!

---

<div align="center">

Dibuat dengan ❤️ oleh **Claude × [BalzyOfficial](https://github.com/BalzyOfficial)**

⭐ Kalau suka, kasih bintang ya!

<sub>Proyek independen, tidak berafiliasi dengan WhatsApp atau Meta.</sub>

</div>
