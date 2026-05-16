# Roadmap & Technical Specification SaaS Undangan Online

**Nama produk sementara:** InviteLux / UndanganKu / Wedvite  
**Target market:** Indonesia, mobile-first, pasangan menikah, keluarga, WO, reseller undangan digital  
**Format dokumen:** PRD + roadmap + technical specification untuk AI agent/developer  
**Rekomendasi stack utama:** Laravel full-stack monolith dengan Blade + Livewire/Alpine atau Inertia + React  
**Mode desain utama:** Mobile-only preview, meskipun dibuka di laptop tetap tampil seperti layar HP

---

## 1. Ringkasan Produk

Produk ini adalah platform SaaS undangan online. User dapat membuat akun, memilih paket berlangganan, memilih template undangan, mengisi data acara, mengatur galeri, RSVP, amplop digital, musik, maps, dan membagikan link undangan kepada tamu.

Platform harus mendukung:
- Registrasi dan login user
- Subscription / paket berbayar
- Template undangan premium
- Editor undangan berbasis form
- Preview mobile-only
- Publish link undangan
- RSVP dan ucapan tamu
- Statistik undangan
- Manajemen pembayaran
- Dashboard user
- Admin panel untuk owner
- Potensi reseller/agency di fase lanjutan

---

## 2. Tujuan Bisnis

### 2.1 Tujuan Utama

1. Membuat SaaS undangan online yang mudah digunakan oleh user non-teknis.
2. Menjual akses template berdasarkan paket subscription.
3. Memberikan pengalaman undangan digital premium, terutama di mobile.
4. Menyediakan sistem yang scalable dan mudah dikembangkan.
5. Membuat produk yang bisa dijual ke:
   - Calon pengantin
   - Wedding organizer
   - Jasa undangan digital
   - Freelancer/reseller
   - Event organizer kecil

### 2.2 Value Proposition

Produk ini bukan sekadar pembuat undangan online biasa, tetapi:
- Mobile-first
- Premium animation
- Banyak template mewah
- Mudah diedit tanpa coding
- Link undangan bisa dipersonalisasi
- Ada RSVP, analytics, amplop digital
- Bisa dipakai oleh reseller/agency ke depannya

---

## 3. Positioning Produk

### 3.1 Masalah Market

Saat ini banyak undangan online murah, tetapi:
- Template terlihat pasaran
- UX kurang premium
- Tidak semua mobile-optimized
- Tidak ada analytics bagus
- Tidak ada sistem subscription serius
- Tidak ada builder yang mudah
- Banyak masih dikerjakan manual

### 3.2 Solusi Produk

Platform ini menyelesaikan masalah tersebut dengan:
- Template premium siap pakai
- Editor form sederhana
- Preview real-time
- Publish otomatis
- Billing otomatis
- Dashboard analytics
- Admin template management
- Sistem extensible untuk SaaS jangka panjang

---

## 4. Target User

### 4.1 User Utama

#### A. Calon Pengantin
Butuh undangan online cepat, bagus, dan mudah dibagikan.

Kebutuhan:
- Pilih template
- Isi data pasangan
- Upload foto
- Masukkan lokasi acara
- Masukkan rekening amplop
- Kirim link ke tamu

#### B. Wedding Organizer
Butuh membuat banyak undangan untuk klien.

Kebutuhan:
- Multi invitation
- Banyak template
- Bisa manage banyak klien
- Bisa analytics RSVP

#### C. Reseller/Freelancer
Menjual ulang undangan digital ke customer.

Kebutuhan:
- Bisa buat banyak undangan
- Bisa custom domain/branding
- Bisa hide brand platform
- Bisa export/share link

#### D. Admin/Owner Platform
Mengelola produk, template, user, payment, subscription, dan analytics bisnis.

---

## 5. Rekomendasi Stack

## 5.1 Opsi Stack Utama: Laravel Monolith

Karena kamu ingin satu project saja, rekomendasi terbaik:

```txt
Backend     : Laravel 12/13
Frontend    : Blade + Livewire + Alpine.js
CSS         : Tailwind CSS
Database    : MySQL atau PostgreSQL
Queue       : Redis + Laravel Queue
Cache       : Redis
Storage     : S3-compatible storage / local storage awal
Payment     : Midtrans / Xendit
Auth        : Laravel Breeze/Fortify/Sanctum
Admin Panel : Filament
Deployment  : Docker + Nginx + PHP-FPM
```

### Kenapa Laravel Cocok?

- Auth cepat dibuat
- Payment webhook mudah
- Admin panel bisa pakai Filament
- Database migration rapi
- Queue dan scheduler bawaan kuat
- Cocok untuk SaaS monolith
- Lebih cepat MVP dibanding microservice

---

## 5.2 Opsi Frontend Dalam Laravel

### Opsi A: Blade + Livewire + Alpine.js

Cocok untuk:
- MVP cepat
- Form editor
- Dashboard
- Admin panel
- Tidak perlu API frontend/backend terpisah

Kelebihan:
- Development cepat
- SEO lebih mudah
- Tidak perlu banyak setup
- Mudah untuk AI agent generate

Kekurangan:
- Interaksi super kompleks tidak sefleksibel React

### Opsi B: Laravel + Inertia + React

Cocok untuk:
- UI lebih modern
- Kamu sudah familiar React/Next.js
- Editor template lebih interaktif

Kelebihan:
- Lebih cocok untuk SaaS dashboard modern
- Bisa pakai component React
- Preview mobile lebih dinamis

Kekurangan:
- Sedikit lebih kompleks dibanding Blade/Livewire

### Rekomendasi Final

Untuk MVP:
```txt
Laravel + Inertia + React + Tailwind + Filament
```

Alasan:
- Dashboard dan editor lebih enak pakai React
- Backend tetap Laravel
- Admin panel tetap bisa pakai Filament
- Satu project tetap bisa jalan

---

## 6. Arsitektur Aplikasi

### 6.1 High-Level Architecture

```txt
User Browser
   |
   | HTTPS
   v
Nginx
   |
   v
Laravel App
   |
   |-- Auth Module
   |-- Billing Module
   |-- Invitation Builder Module
   |-- Template Module
   |-- RSVP Module
   |-- Analytics Module
   |-- Admin Module
   |-- Webhook Module
   |
   |-- MySQL/PostgreSQL
   |-- Redis Queue
   |-- Object Storage
   |-- Payment Gateway
```

### 6.2 Modul Utama

1. Authentication
2. User Subscription
3. Invitation Management
4. Template Management
5. Invitation Editor
6. Public Invitation Viewer
7. RSVP & Guestbook
8. Digital Gift
9. Analytics
10. Payment Gateway
11. Admin Panel
12. Notification
13. Reseller/Team Management, fase lanjutan

---

# 7. Frontend Roadmap

Frontend harus dibagi menjadi beberapa area:

1. Public marketing website
2. Authentication pages
3. User onboarding
4. Subscription & billing pages
5. Dashboard user
6. Invitation builder/editor
7. Mobile invitation preview
8. Public invitation page
9. Analytics page
10. Account settings
11. Admin pages

---

## 8. Public Website Pages

## 8.1 Landing Page

**Route:**
```txt
GET /
```

### Tujuan
Menjual produk kepada pengunjung.

### Section yang harus ada
1. Hero section
2. Preview template mobile
3. Keunggulan produk
4. Cara kerja
5. Template showcase
6. Paket harga
7. Testimonial
8. FAQ
9. CTA daftar
10. Footer

### Komponen
- Navbar
- HeroCTA
- MobilePreviewMockup
- FeatureCards
- PricingCards
- TemplateCarousel
- FAQAccordion
- Footer

### CTA
- "Mulai Buat Undangan"
- "Lihat Template"
- "Coba Gratis"

### Data yang ditampilkan
- Jumlah template
- Harga paket
- Fitur utama
- Preview template

---

## 8.2 Pricing Page

**Route:**
```txt
GET /pricing
```

### Tujuan
Menjelaskan paket subscription.

### Paket Awal Rekomendasi

#### Free Trial
Harga: Rp0  
Durasi: 7 hari  
Limit:
- 1 undangan draft
- Tidak bisa publish
- Watermark aktif
- Template basic saja

#### Basic
Harga: Rp49.000/bulan  
Fitur:
- 1 active invitation
- Basic templates
- RSVP
- Guestbook
- Share link
- Watermark platform

#### Premium
Harga: Rp99.000/bulan  
Fitur:
- 5 active invitations
- Premium templates
- No watermark
- Amplop digital
- Analytics basic
- Music
- Gallery up to 20 photos

#### Business / Reseller
Harga: Rp249.000/bulan  
Fitur:
- 30 active invitations
- Semua template
- No watermark
- Analytics advanced
- Custom slug
- Client management
- Priority support

### Komponen
- PricingToggle monthly/yearly
- PricingCard
- FeatureComparisonTable
- FAQBilling

---

## 8.3 Template Showcase Page

**Route:**
```txt
GET /templates
```

### Tujuan
User bisa melihat katalog template sebelum daftar.

### Fitur
- Search template
- Filter kategori:
  - Premium
  - Minimalist
  - Luxury
  - Floral
  - Islamic
  - Batak
  - Jawa
  - Chinese
  - Birthday
  - Corporate
- Preview mobile-only
- CTA pakai template

### Komponen
- TemplateGrid
- TemplateFilter
- TemplateCard
- MobileTemplatePreviewModal

---

## 8.4 Template Detail Page

**Route:**
```txt
GET /templates/{slug}
```

### Isi halaman
- Preview template
- Deskripsi template
- Kategori
- Fitur template
- Paket yang bisa memakai template
- Tombol "Gunakan Template"

### Rules
- Jika belum login: redirect ke register/login
- Jika paket user tidak cukup: redirect upgrade
- Jika sudah eligible: create invitation draft dari template

---

## 8.5 Contact Page

**Route:**
```txt
GET /contact
```

### Field
- Nama
- Email
- WhatsApp
- Pesan

### Fungsi
- Simpan ke table contact_messages
- Kirim email notifikasi ke admin

---

## 8.6 FAQ Page

**Route:**
```txt
GET /faq
```

Isi:
- Cara membuat undangan
- Cara pembayaran
- Cara publish
- Cara ganti template
- Cara upload foto
- Apakah bisa custom
- Apakah bisa refund
- Apakah undangan aktif selamanya

---

## 8.7 Terms Page

**Route:**
```txt
GET /terms
```

Isi:
- Syarat penggunaan
- Batasan konten
- Larangan upload konten ilegal
- Aturan subscription
- Aturan refund
- Hak platform

---

## 8.8 Privacy Policy Page

**Route:**
```txt
GET /privacy
```

Isi:
- Data yang dikumpulkan
- Data tamu undangan
- Data pembayaran
- Penggunaan cookies
- Retensi data
- Penghapusan akun

---

# 9. Authentication Pages

## 9.1 Register Page

**Route:**
```txt
GET /register
POST /register
```

### Field
- name
- email
- phone
- password
- password_confirmation
- agree_terms

### Validasi
- name required max 100
- email required unique valid email
- phone nullable/required, format Indonesia
- password min 8
- agree_terms wajib true

### Setelah register
- Auto login
- Redirect ke onboarding
- Kirim email verifikasi, optional MVP
- Buat trial subscription, optional

### UI
- Mobile-friendly
- Social login optional
- Link ke login
- Checkbox terms

---

## 9.2 Login Page

**Route:**
```txt
GET /login
POST /login
```

### Field
- email
- password
- remember_me

### Rules
- Jika login berhasil redirect ke dashboard
- Jika user belum verified, tampilkan alert
- Jika akun banned/suspended, tampilkan error

---

## 9.3 Forgot Password Page

**Route:**
```txt
GET /forgot-password
POST /forgot-password
```

### Field
- email

### Flow
1. User input email
2. Sistem generate token
3. Sistem kirim link reset password
4. Link berlaku misalnya 60 menit

---

## 9.4 Reset Password Page

**Route:**
```txt
GET /reset-password/{token}
POST /reset-password
```

### Field
- email
- token
- password
- password_confirmation

---

## 9.5 Email Verification Page

**Route:**
```txt
GET /email/verify
POST /email/verification-notification
GET /email/verify/{id}/{hash}
```

### Fitur
- Tampilkan status belum verifikasi
- Tombol resend verification
- Setelah verified redirect dashboard

---

## 9.6 Change Password Page

**Route:**
```txt
GET /settings/security
PUT /settings/password
```

### Field
- current_password
- new_password
- new_password_confirmation

---

## 9.7 Logout

**Route:**
```txt
POST /logout
```

---

# 10. Onboarding Flow

## 10.1 Onboarding Page

**Route:**
```txt
GET /onboarding
POST /onboarding
```

### Tujuan
Mengumpulkan preferensi awal user.

### Step

#### Step 1: Tujuan Penggunaan
Field:
- usage_type
  - personal
  - wedding_organizer
  - reseller
  - event_organizer

#### Step 2: Jenis Undangan
Field:
- invitation_type_preference
  - wedding
  - birthday
  - khitan
  - corporate
  - other

#### Step 3: Pilih Paket
- free trial
- basic
- premium
- business

#### Step 4: Pilih Template Pertama
- Tampilkan beberapa template populer

### Setelah selesai
- Redirect ke dashboard
- Jika pilih paket berbayar, redirect checkout

---

# 11. User Dashboard Pages

## 11.1 Dashboard Home

**Route:**
```txt
GET /dashboard
```

### Isi
- Greeting
- Subscription status
- Quick stats
- Active invitations
- Draft invitations
- Recent RSVP
- CTA create invitation
- CTA upgrade plan jika limit tercapai

### Cards
1. Total undangan
2. Active undangan
3. Total views
4. Total RSVP
5. Subscription expiry

### Empty State
Jika belum punya undangan:
- Tampilkan CTA "Buat Undangan Pertama"
- Tampilkan rekomendasi template

---

## 11.2 My Invitations Page

**Route:**
```txt
GET /dashboard/invitations
```

### Fitur
- List undangan
- Filter status:
  - draft
  - published
  - archived
  - expired
- Search by title/name
- Sort latest
- Button create new

### Card Invitation
Data:
- Cover thumbnail
- Title
- Event date
- Status
- Template name
- Public URL
- Views
- RSVP count
- Actions:
  - Edit
  - Preview
  - Publish/Unpublish
  - Duplicate
  - Analytics
  - Delete

---

## 11.3 Create Invitation Page

**Route:**
```txt
GET /dashboard/invitations/create
POST /dashboard/invitations
```

### Flow
1. Pilih jenis acara
2. Pilih template
3. Buat draft
4. Redirect ke editor

### Field minimal saat create
- type
- template_id
- title
- event_date optional

### Rules
- Cek subscription active
- Cek limit active invitations
- Cek template access berdasarkan plan
- Jika tidak valid, redirect upgrade

---

## 11.4 Invitation Editor Page

**Route:**
```txt
GET /dashboard/invitations/{id}/edit
PUT /dashboard/invitations/{id}
```

### Tujuan
Tempat user mengisi semua konten undangan.

### Layout
Karena user mayoritas mobile, tetapi editor bisa desktop-friendly:
- Kiri: form editor
- Kanan: mobile-only preview
- Di mobile: tab Form / Preview

### Editor Sections
1. Basic Info
2. Couple Info
3. Event Info
4. Story
5. Gallery
6. RSVP Settings
7. Gift Settings
8. Music Settings
9. Theme Settings
10. SEO & Share Settings
11. Publish Settings

---

# 12. Detail Form Editor Undangan

## 12.1 Basic Info Form

### Field
- invitation_title
- invitation_type
- slug
- event_date
- timezone
- opening_text
- closing_text
- guest_greeting_text
- is_published

### Contoh field:
```json
{
  "title": "The Wedding of Arga & Naya",
  "slug": "arga-naya",
  "type": "wedding",
  "event_date": "2026-12-12",
  "timezone": "Asia/Jakarta",
  "opening_text": "Dengan penuh rasa syukur...",
  "closing_text": "Terima kasih atas doa dan restunya."
}
```

### Validasi
- title required
- slug unique globally
- slug only lowercase, number, dash
- event_date nullable date
- type required

---

## 12.2 Couple Info Form

### Field Groom
- groom_full_name
- groom_short_name
- groom_father_name
- groom_mother_name
- groom_instagram
- groom_photo

### Field Bride
- bride_full_name
- bride_short_name
- bride_father_name
- bride_mother_name
- bride_instagram
- bride_photo

### Support event non-wedding
Untuk jenis undangan lain, gunakan generic `hosts` di fase lanjutan.

---

## 12.3 Event Info Form

User bisa menambahkan banyak event:
- Akad
- Resepsi
- Pemberkatan
- Ngunduh mantu
- After party
- Acara adat

### Field per event
- title
- date
- start_time
- end_time
- timezone
- venue_name
- address
- city
- province
- google_maps_url
- latitude
- longitude
- dress_code
- notes

### UI
- Dynamic repeatable form
- Button add event
- Button remove event
- Drag reorder events

---

## 12.4 Love Story Form

### Field
- title
- story_date
- content
- image
- sort_order

### UI
- Timeline builder
- Add story item
- Drag reorder

---

## 12.5 Gallery Form

### Field
- image
- caption
- sort_order
- is_cover

### Limit by plan
- Basic: 5 photos
- Premium: 20 photos
- Business: 100 photos

### Upload Rules
- jpg/jpeg/png/webp
- max 2MB/photo, MVP
- auto compress image
- generate thumbnail

---

## 12.6 RSVP Settings Form

### Field
- rsvp_enabled
- rsvp_deadline
- allow_guest_count
- max_guest_per_rsvp
- rsvp_note
- show_rsvp_publicly
- require_phone

### RSVP fields public
- name
- phone
- attendance_status
- guest_count
- message

### Attendance status
- attending
- not_attending
- maybe

---

## 12.7 Guestbook Settings Form

### Field
- guestbook_enabled
- moderate_messages
- show_messages_publicly
- allow_emoji

### Rules
Jika moderate_messages true:
- Ucapan masuk status pending
- User harus approve dulu

---

## 12.8 Digital Gift Form

### Field
- gift_enabled
- gift_note
- bank_accounts[]

### Per rekening:
- bank_name
- account_number
- account_holder_name
- qr_image optional
- is_active
- sort_order

### Bank/E-wallet
- BCA
- BRI
- BNI
- Mandiri
- CIMB
- SeaBank
- Jago
- GoPay
- OVO
- DANA
- ShopeePay
- QRIS, jika ada

---

## 12.9 Music Settings Form

### Field
- music_enabled
- music_type
  - default_library
  - upload
  - external_url
- music_url
- music_file
- autoplay_hint_text

### Rules
Browser mobile sering membatasi autoplay audio. Maka:
- Music dimulai setelah user klik "Buka Undangan"
- Button toggle music selalu tampil setelah dibuka

---

## 12.10 Theme Settings Form

### Field
- selected_template_id
- color_palette
- font_pair
- animation_level
  - none
  - soft
  - premium
  - luxury
- background_style
- custom_css optional for admin/business

### Rules
- Template premium hanya untuk paket Premium/Business
- User bisa switch template tanpa menghapus content

---

## 12.11 SEO & Share Settings Form

### Field
- meta_title
- meta_description
- og_image
- whatsapp_share_text

### Contoh share text:
```txt
Assalamu'alaikum, kami mengundang Bapak/Ibu/Saudara/i untuk hadir di acara pernikahan kami:
{public_url}
```

---

## 12.12 Publish Settings

### Field
- is_published
- published_at
- expires_at
- password_protected
- access_password
- show_watermark

### Rules
- Free trial tidak bisa publish, atau publish dengan watermark
- Basic publish dengan watermark
- Premium no watermark
- Business no watermark + custom branding

---

# 13. Public Invitation Page

## 13.1 Public Route

```txt
GET /i/{slug}
GET /u/{slug}
GET /invite/{slug}
```

Rekomendasi:
```txt
GET /i/{slug}
```

### Tujuan
Menampilkan undangan online.

### Rules
- Jika slug tidak ditemukan: 404
- Jika belum published: 404 atau page "Undangan belum aktif"
- Jika expired: tampilkan page expired
- Jika password protected: tampilkan form password
- Track page view
- Mobile-only layout walau desktop
- Load template component berdasarkan template_id

---

## 13.2 Guest Personalization

### Route
```txt
GET /i/{slug}?to=Nama+Tamu
```

Atau lebih advanced:
```txt
GET /i/{slug}/to/{guest_token}
```

### Fitur
- Tampilkan "Kepada Yth. Nama Tamu"
- Bisa tracking RSVP per guest
- Bisa generate personalized link dari dashboard

---

## 13.3 Public Invitation Sections

Template harus mendukung section:
1. Opening cover
2. Main hero
3. Couple profile
4. Quote/ayat/doa
5. Countdown
6. Event detail
7. Maps
8. Love story
9. Gallery
10. RSVP
11. Guestbook
12. Digital gift
13. Closing
14. Music toggle
15. Share button

---

## 13.4 Public RSVP Form

### Endpoint
```txt
POST /i/{slug}/rsvp
```

### Field
- name
- phone
- attendance_status
- guest_count
- message

### Validasi
- name required
- attendance_status required
- guest_count min 1 max sesuai setting
- phone required jika setting require_phone true

### Setelah submit
- Tampilkan success message
- Simpan RSVP
- Update analytics
- Optional kirim notification ke owner

---

## 13.5 Public Guestbook

### Endpoint
```txt
GET /i/{slug}/messages
POST /i/{slug}/messages
```

### Rules
- Jika moderation off: langsung publish
- Jika moderation on: status pending
- Anti-spam:
  - rate limit IP
  - honeypot field
  - optional captcha

---

# 14. Analytics Pages

## 14.1 Invitation Analytics Page

**Route:**
```txt
GET /dashboard/invitations/{id}/analytics
```

### Data
- Total views
- Unique visitors
- Views today
- Views last 7 days
- Views last 30 days
- RSVP attending
- RSVP not attending
- RSVP maybe
- Guestbook count
- Top referral
- Device breakdown
- Browser breakdown
- Location approximation by IP, optional

### Charts
- Line chart views by date
- Pie chart RSVP status
- Bar chart device/browser
- Table recent visitors

### Important
Jangan simpan data sensitif berlebihan. Untuk MVP cukup:
- IP hash
- user agent
- referer
- date
- country/city optional jika pakai IP geolocation

---

## 14.2 Account Analytics Page

**Route:**
```txt
GET /dashboard/analytics
```

### Data
- Total all invitation views
- Total RSVP all invitations
- Top performing invitation
- Conversion rate RSVP
- Active invitation count

---

# 15. Billing & Subscription Pages

## 15.1 Billing Overview Page

**Route:**
```txt
GET /dashboard/billing
```

### Tampilkan
- Current plan
- Status subscription
- Start date
- End date / next billing date
- Usage limits
- Payment history
- Button upgrade
- Button cancel subscription
- Button update payment method, jika payment gateway support

---

## 15.2 Checkout Page

**Route:**
```txt
GET /checkout?plan=premium
POST /checkout
```

### Flow
1. User pilih plan
2. Sistem buat invoice/order
3. Sistem request payment token/link ke gateway
4. User bayar
5. Gateway kirim webhook
6. Sistem update payment paid
7. Sistem aktifkan subscription
8. Redirect success page

### Data Checkout
- plan_id
- billing_period
  - monthly
  - yearly
- coupon_code optional
- amount
- tax optional
- total

---

## 15.3 Payment Success Page

**Route:**
```txt
GET /payment/success
```

Isi:
- Payment successful
- Current plan
- CTA ke dashboard
- CTA buat undangan

---

## 15.4 Payment Failed Page

**Route:**
```txt
GET /payment/failed
```

Isi:
- Payment failed
- Reason jika tersedia
- Retry button
- Contact support

---

## 15.5 Payment Pending Page

**Route:**
```txt
GET /payment/pending
```

Isi:
- Payment pending
- Instruksi bayar
- Refresh status

---

## 15.6 Invoices Page

**Route:**
```txt
GET /dashboard/billing/invoices
```

Tampilkan:
- Invoice number
- Plan
- Amount
- Status
- Date
- Download invoice PDF optional

---

## 15.7 Upgrade/Downgrade Plan

**Route:**
```txt
GET /dashboard/billing/upgrade
POST /dashboard/billing/change-plan
```

Rules:
- Upgrade langsung aktif setelah payment paid
- Downgrade berlaku periode berikutnya
- Jika subscription recurring gateway support, update plan di gateway
- Jika manual invoice, buat order baru

---

## 15.8 Cancel Subscription

**Route:**
```txt
POST /dashboard/billing/cancel
```

Rules:
- Mark subscription cancel_at_period_end
- User tetap bisa pakai sampai expired_at
- Jangan langsung hapus data

---

# 16. Account Settings Pages

## 16.1 Profile Settings

**Route:**
```txt
GET /dashboard/settings/profile
PUT /dashboard/settings/profile
```

Field:
- name
- email
- phone
- avatar

Rules:
- Jika email diganti, perlu verifikasi ulang
- Phone optional

---

## 16.2 Security Settings

**Route:**
```txt
GET /dashboard/settings/security
```

Fitur:
- Change password
- Active sessions, optional
- 2FA, fase lanjutan

---

## 16.3 Notification Settings

**Route:**
```txt
GET /dashboard/settings/notifications
PUT /dashboard/settings/notifications
```

Field:
- email_rsvp_notification
- email_payment_notification
- whatsapp_notification optional
- marketing_email

---

## 16.4 Delete Account

**Route:**
```txt
DELETE /dashboard/settings/account
```

Rules:
- Minta password confirm
- Soft delete user
- Unpublish invitations
- Cancel subscription
- Retain payment history untuk audit

---

# 17. Admin Panel

Rekomendasi gunakan **Filament** agar cepat.

## 17.1 Admin Dashboard

**Route:**
```txt
GET /admin
```

Data:
- Total users
- Active subscribers
- MRR
- Total payments
- Failed payments
- Total invitations
- Published invitations
- Template usage

---

## 17.2 User Management

Fitur:
- List users
- Search by name/email/phone
- View detail user
- Edit user
- Suspend user
- Manually assign plan
- View invitations
- View payment history

---

## 17.3 Plan Management

Fitur:
- Create plan
- Edit plan
- Disable plan
- Set price
- Set limits
- Set features

Field:
- name
- slug
- description
- price_monthly
- price_yearly
- max_invitations
- max_photos
- premium_templates
- remove_watermark
- analytics_level
- is_active

---

## 17.4 Template Management

Fitur:
- Create template
- Edit template
- Upload thumbnail
- Set category
- Set access plan
- Set config schema
- Set preview data
- Activate/deactivate
- Duplicate template

Field:
- name
- slug
- description
- category
- type
- component_key
- thumbnail_url
- preview_url
- is_premium
- minimum_plan_id
- config_schema JSON
- default_content JSON
- is_active

---

## 17.5 Invitation Management

Fitur:
- List all invitations
- Search by owner/title/slug
- View invitation
- Force unpublish
- Delete/restore
- Check abuse report

---

## 17.6 Payment Management

Fitur:
- List invoices/payments
- Filter by status
- View gateway payload
- Manual mark paid, admin only
- Refund record, if supported
- Export CSV

---

## 17.7 Coupon Management

Fitur:
- Create coupon
- Edit coupon
- Limit usage
- Expiry date
- Plan restriction

Field:
- code
- type
  - fixed
  - percentage
- value
- max_redemptions
- redeemed_count
- starts_at
- expires_at
- active

---

## 17.8 Contact Messages

Fitur:
- View contact form messages
- Mark as read
- Reply status

---

## 17.9 System Settings

Fitur:
- Site name
- Logo
- Default watermark
- Payment gateway mode
- Maintenance mode
- Default trial days
- Support email/WhatsApp

---

# 18. Backend API / Route Specification

Karena pakai Laravel monolith, route bisa berbentuk web routes + API routes. Namun tetap tuliskan endpoint agar jelas untuk AI agent.

---

## 18.1 Auth Routes

```txt
POST   /register
POST   /login
POST   /logout
POST   /forgot-password
POST   /reset-password
GET    /email/verify
POST   /email/verification-notification
GET    /email/verify/{id}/{hash}
```

---

## 18.2 User Profile Routes

```txt
GET    /dashboard/settings/profile
PUT    /dashboard/settings/profile
PUT    /dashboard/settings/password
PUT    /dashboard/settings/notifications
DELETE /dashboard/settings/account
```

---

## 18.3 Plan Routes

```txt
GET /pricing
GET /api/plans
GET /api/plans/{slug}
```

Response plan:
```json
{
  "id": 1,
  "name": "Premium",
  "slug": "premium",
  "price_monthly": 99000,
  "price_yearly": 990000,
  "max_invitations": 5,
  "max_photos": 20,
  "features": {
    "premium_templates": true,
    "remove_watermark": true,
    "analytics": "basic",
    "digital_gift": true
  }
}
```

---

## 18.4 Subscription Routes

```txt
GET    /dashboard/billing
POST   /checkout
GET    /payment/success
GET    /payment/failed
GET    /payment/pending
POST   /dashboard/billing/change-plan
POST   /dashboard/billing/cancel
GET    /dashboard/billing/invoices
```

---

## 18.5 Payment Webhook Routes

```txt
POST /webhooks/midtrans
POST /webhooks/xendit
```

Rules:
- Verify signature
- Idempotent processing
- Store raw payload
- Update payment
- Update subscription
- Log errors
- Return 200 fast

---

## 18.6 Template Routes

```txt
GET /templates
GET /templates/{slug}
GET /api/templates
GET /api/templates/{id}
```

Admin:
```txt
GET    /admin/templates
POST   /admin/templates
GET    /admin/templates/{id}
PUT    /admin/templates/{id}
DELETE /admin/templates/{id}
POST   /admin/templates/{id}/duplicate
```

---

## 18.7 Invitation Routes

User dashboard:
```txt
GET    /dashboard/invitations
GET    /dashboard/invitations/create
POST   /dashboard/invitations
GET    /dashboard/invitations/{id}
GET    /dashboard/invitations/{id}/edit
PUT    /dashboard/invitations/{id}
DELETE /dashboard/invitations/{id}
POST   /dashboard/invitations/{id}/publish
POST   /dashboard/invitations/{id}/unpublish
POST   /dashboard/invitations/{id}/duplicate
```

API for editor:
```txt
GET    /api/invitations/{id}
PUT    /api/invitations/{id}/basic
PUT    /api/invitations/{id}/couple
PUT    /api/invitations/{id}/events
PUT    /api/invitations/{id}/stories
PUT    /api/invitations/{id}/gallery
PUT    /api/invitations/{id}/rsvp-settings
PUT    /api/invitations/{id}/gift-settings
PUT    /api/invitations/{id}/music-settings
PUT    /api/invitations/{id}/theme-settings
PUT    /api/invitations/{id}/seo-settings
```

Public:
```txt
GET  /i/{slug}
POST /i/{slug}/rsvp
POST /i/{slug}/guestbook
GET  /i/{slug}/guestbook
POST /i/{slug}/track-view
```

---

## 18.8 Media Upload Routes

```txt
POST   /api/media/upload
DELETE /api/media/{id}
POST   /api/invitations/{id}/gallery/upload
DELETE /api/invitations/{id}/gallery/{galleryId}
PUT    /api/invitations/{id}/gallery/reorder
```

Upload categories:
- couple_photo
- gallery
- cover
- og_image
- music
- gift_qr

Rules:
- Check owner
- Check plan limit
- Compress image
- Store metadata
- Generate thumbnail

---

## 18.9 RSVP Routes

Dashboard:
```txt
GET    /dashboard/invitations/{id}/rsvps
GET    /api/invitations/{id}/rsvps
PUT    /api/rsvps/{id}
DELETE /api/rsvps/{id}
POST   /api/rsvps/{id}/approve
POST   /api/rsvps/{id}/reject
GET    /api/invitations/{id}/rsvps/export
```

Public:
```txt
POST /i/{slug}/rsvp
```

---

## 18.10 Guestbook Routes

Dashboard:
```txt
GET    /dashboard/invitations/{id}/guestbook
GET    /api/invitations/{id}/guestbook
POST   /api/guestbook/{id}/approve
POST   /api/guestbook/{id}/hide
DELETE /api/guestbook/{id}
```

Public:
```txt
GET  /i/{slug}/messages
POST /i/{slug}/messages
```

---

## 18.11 Analytics Routes

```txt
GET /dashboard/analytics
GET /dashboard/invitations/{id}/analytics
GET /api/invitations/{id}/analytics/summary
GET /api/invitations/{id}/analytics/views
GET /api/invitations/{id}/analytics/rsvp
```

Tracking:
```txt
POST /api/track/invitation-view
POST /api/track/invitation-event
```

Events:
- page_view
- open_invitation
- click_maps
- play_music
- submit_rsvp
- copy_bank_account
- share_whatsapp

---

## 18.12 Guest Link Routes

```txt
GET    /dashboard/invitations/{id}/guests
POST   /api/invitations/{id}/guests
POST   /api/invitations/{id}/guests/import
GET    /api/invitations/{id}/guests/export
DELETE /api/guests/{id}
```

Guest fields:
- name
- phone
- group
- token
- personalized_url
- rsvp_status

---

# 19. Database Design

Gunakan MySQL atau PostgreSQL. Rekomendasi PostgreSQL jika ingin JSON dan analytics lebih kuat, tetapi MySQL juga cukup.

---

## 19.1 users

```sql
id BIGINT PK
name VARCHAR(100)
email VARCHAR(150) UNIQUE
phone VARCHAR(30) NULL
password VARCHAR(255)
avatar_path VARCHAR(255) NULL
email_verified_at TIMESTAMP NULL
is_admin BOOLEAN DEFAULT false
is_suspended BOOLEAN DEFAULT false
last_login_at TIMESTAMP NULL
onboarding_completed_at TIMESTAMP NULL
remember_token VARCHAR(100) NULL
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

Indexes:
- email unique
- phone
- is_admin
- deleted_at

---

## 19.2 user_profiles

```sql
id BIGINT PK
user_id BIGINT FK users.id
usage_type VARCHAR(50) NULL
company_name VARCHAR(150) NULL
whatsapp_number VARCHAR(30) NULL
timezone VARCHAR(50) DEFAULT 'Asia/Jakarta'
locale VARCHAR(10) DEFAULT 'id'
created_at TIMESTAMP
updated_at TIMESTAMP
```

---

## 19.3 plans

```sql
id BIGINT PK
name VARCHAR(100)
slug VARCHAR(100) UNIQUE
description TEXT NULL
price_monthly INTEGER DEFAULT 0
price_yearly INTEGER DEFAULT 0
currency VARCHAR(10) DEFAULT 'IDR'
trial_days INTEGER DEFAULT 0
max_invitations INTEGER DEFAULT 1
max_published_invitations INTEGER DEFAULT 1
max_photos_per_invitation INTEGER DEFAULT 5
max_guests_per_invitation INTEGER DEFAULT 100
max_storage_mb INTEGER DEFAULT 100
features JSON
is_active BOOLEAN DEFAULT true
sort_order INTEGER DEFAULT 0
created_at TIMESTAMP
updated_at TIMESTAMP
```

Example features JSON:
```json
{
  "premium_templates": true,
  "remove_watermark": true,
  "digital_gift": true,
  "music": true,
  "analytics": "basic",
  "custom_domain": false,
  "client_management": false,
  "export_rsvp": true
}
```

---

## 19.4 subscriptions

```sql
id BIGINT PK
user_id BIGINT FK users.id
plan_id BIGINT FK plans.id
status VARCHAR(50)
billing_period VARCHAR(20)
gateway VARCHAR(50) NULL
gateway_subscription_id VARCHAR(150) NULL
gateway_customer_id VARCHAR(150) NULL
starts_at TIMESTAMP
current_period_start TIMESTAMP NULL
current_period_end TIMESTAMP NULL
trial_ends_at TIMESTAMP NULL
cancel_at_period_end BOOLEAN DEFAULT false
cancelled_at TIMESTAMP NULL
ended_at TIMESTAMP NULL
created_at TIMESTAMP
updated_at TIMESTAMP
```

Status:
- trialing
- active
- past_due
- cancelled
- expired
- unpaid

Indexes:
- user_id
- plan_id
- status
- gateway_subscription_id

---

## 19.5 payments

```sql
id BIGINT PK
user_id BIGINT FK users.id
subscription_id BIGINT FK subscriptions.id NULL
plan_id BIGINT FK plans.id NULL
invoice_number VARCHAR(100) UNIQUE
gateway VARCHAR(50)
gateway_order_id VARCHAR(150) UNIQUE NULL
gateway_transaction_id VARCHAR(150) NULL
amount INTEGER
discount_amount INTEGER DEFAULT 0
tax_amount INTEGER DEFAULT 0
total_amount INTEGER
currency VARCHAR(10) DEFAULT 'IDR'
status VARCHAR(50)
payment_method VARCHAR(100) NULL
payment_url TEXT NULL
paid_at TIMESTAMP NULL
expired_at TIMESTAMP NULL
raw_response JSON NULL
created_at TIMESTAMP
updated_at TIMESTAMP
```

Status:
- pending
- paid
- failed
- expired
- refunded
- cancelled

---

## 19.6 payment_webhook_logs

```sql
id BIGINT PK
gateway VARCHAR(50)
event_type VARCHAR(100) NULL
external_id VARCHAR(150) NULL
payload JSON
headers JSON NULL
signature_valid BOOLEAN DEFAULT false
processed BOOLEAN DEFAULT false
processing_error TEXT NULL
processed_at TIMESTAMP NULL
created_at TIMESTAMP
updated_at TIMESTAMP
```

Purpose:
- Debug webhook
- Idempotency
- Audit payment event

---

## 19.7 coupons

```sql
id BIGINT PK
code VARCHAR(50) UNIQUE
description TEXT NULL
type VARCHAR(20)
value INTEGER
max_redemptions INTEGER NULL
redeemed_count INTEGER DEFAULT 0
starts_at TIMESTAMP NULL
expires_at TIMESTAMP NULL
is_active BOOLEAN DEFAULT true
created_at TIMESTAMP
updated_at TIMESTAMP
```

Type:
- fixed
- percentage

---

## 19.8 coupon_redemptions

```sql
id BIGINT PK
coupon_id BIGINT FK coupons.id
user_id BIGINT FK users.id
payment_id BIGINT FK payments.id NULL
redeemed_at TIMESTAMP
created_at TIMESTAMP
updated_at TIMESTAMP
```

---

## 19.9 template_categories

```sql
id BIGINT PK
name VARCHAR(100)
slug VARCHAR(100) UNIQUE
description TEXT NULL
sort_order INTEGER DEFAULT 0
is_active BOOLEAN DEFAULT true
created_at TIMESTAMP
updated_at TIMESTAMP
```

---

## 19.10 templates

```sql
id BIGINT PK
category_id BIGINT FK template_categories.id NULL
name VARCHAR(150)
slug VARCHAR(150) UNIQUE
description TEXT NULL
type VARCHAR(50)
component_key VARCHAR(150)
thumbnail_path VARCHAR(255) NULL
preview_image_path VARCHAR(255) NULL
preview_url VARCHAR(255) NULL
is_premium BOOLEAN DEFAULT false
minimum_plan_id BIGINT FK plans.id NULL
config_schema JSON NULL
default_content JSON NULL
default_theme JSON NULL
supported_sections JSON NULL
is_active BOOLEAN DEFAULT true
sort_order INTEGER DEFAULT 0
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

Type:
- wedding
- birthday
- khitan
- corporate
- general

component_key example:
```txt
premium_luxury_mobile_v1
floral_soft_mobile_v1
batak_gold_mobile_v1
```

---

## 19.11 invitations

```sql
id BIGINT PK
user_id BIGINT FK users.id
template_id BIGINT FK templates.id
title VARCHAR(200)
slug VARCHAR(150) UNIQUE
type VARCHAR(50)
status VARCHAR(50)
event_date DATE NULL
timezone VARCHAR(50) DEFAULT 'Asia/Jakarta'
cover_image_path VARCHAR(255) NULL
opening_text TEXT NULL
closing_text TEXT NULL
guest_greeting_text TEXT NULL
meta_title VARCHAR(200) NULL
meta_description TEXT NULL
og_image_path VARCHAR(255) NULL
whatsapp_share_text TEXT NULL
theme_settings JSON NULL
settings JSON NULL
is_published BOOLEAN DEFAULT false
published_at TIMESTAMP NULL
expires_at TIMESTAMP NULL
password_protected BOOLEAN DEFAULT false
access_password_hash VARCHAR(255) NULL
show_watermark BOOLEAN DEFAULT true
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

Status:
- draft
- published
- archived
- expired

Indexes:
- user_id
- template_id
- slug unique
- status
- is_published
- event_date

---

## 19.12 invitation_couples

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
groom_full_name VARCHAR(150) NULL
groom_short_name VARCHAR(80) NULL
groom_father_name VARCHAR(150) NULL
groom_mother_name VARCHAR(150) NULL
groom_instagram VARCHAR(100) NULL
groom_photo_path VARCHAR(255) NULL
bride_full_name VARCHAR(150) NULL
bride_short_name VARCHAR(80) NULL
bride_father_name VARCHAR(150) NULL
bride_mother_name VARCHAR(150) NULL
bride_instagram VARCHAR(100) NULL
bride_photo_path VARCHAR(255) NULL
created_at TIMESTAMP
updated_at TIMESTAMP
```

Untuk non-wedding, bisa dibuat table `invitation_hosts` di fase lanjutan.

---

## 19.13 invitation_events

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
title VARCHAR(150)
event_date DATE
start_time TIME NULL
end_time TIME NULL
timezone VARCHAR(50) DEFAULT 'Asia/Jakarta'
venue_name VARCHAR(200) NULL
address TEXT NULL
city VARCHAR(100) NULL
province VARCHAR(100) NULL
google_maps_url TEXT NULL
latitude DECIMAL(10, 7) NULL
longitude DECIMAL(10, 7) NULL
dress_code VARCHAR(150) NULL
notes TEXT NULL
sort_order INTEGER DEFAULT 0
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

---

## 19.14 invitation_stories

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
title VARCHAR(150)
story_date DATE NULL
content TEXT
image_path VARCHAR(255) NULL
sort_order INTEGER DEFAULT 0
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

---

## 19.15 invitation_galleries

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
image_path VARCHAR(255)
thumbnail_path VARCHAR(255) NULL
caption VARCHAR(255) NULL
is_cover BOOLEAN DEFAULT false
sort_order INTEGER DEFAULT 0
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

---

## 19.16 invitation_bank_accounts

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
bank_name VARCHAR(100)
account_number VARCHAR(100)
account_holder_name VARCHAR(150)
qr_image_path VARCHAR(255) NULL
is_active BOOLEAN DEFAULT true
sort_order INTEGER DEFAULT 0
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

---

## 19.17 invitation_music

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
enabled BOOLEAN DEFAULT false
type VARCHAR(50)
title VARCHAR(150) NULL
artist VARCHAR(150) NULL
file_path VARCHAR(255) NULL
external_url TEXT NULL
library_music_id BIGINT NULL
created_at TIMESTAMP
updated_at TIMESTAMP
```

Type:
- library
- upload
- external_url

---

## 19.18 guests

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
name VARCHAR(150)
phone VARCHAR(30) NULL
email VARCHAR(150) NULL
group_name VARCHAR(100) NULL
token VARCHAR(100) UNIQUE
personalized_url TEXT NULL
invited_count INTEGER DEFAULT 1
notes TEXT NULL
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

---

## 19.19 rsvps

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
guest_id BIGINT FK guests.id NULL
name VARCHAR(150)
phone VARCHAR(30) NULL
attendance_status VARCHAR(50)
guest_count INTEGER DEFAULT 1
message TEXT NULL
status VARCHAR(50) DEFAULT 'approved'
ip_address_hash VARCHAR(255) NULL
user_agent TEXT NULL
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

attendance_status:
- attending
- not_attending
- maybe

status:
- pending
- approved
- rejected

---

## 19.20 guestbook_messages

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
guest_id BIGINT FK guests.id NULL
name VARCHAR(150)
message TEXT
status VARCHAR(50) DEFAULT 'approved'
ip_address_hash VARCHAR(255) NULL
user_agent TEXT NULL
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

Status:
- pending
- approved
- hidden
- rejected

---

## 19.21 invitation_views

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
guest_id BIGINT FK guests.id NULL
session_id VARCHAR(150) NULL
ip_address_hash VARCHAR(255) NULL
user_agent TEXT NULL
device_type VARCHAR(50) NULL
browser VARCHAR(100) NULL
os VARCHAR(100) NULL
referer TEXT NULL
country VARCHAR(100) NULL
city VARCHAR(100) NULL
viewed_at TIMESTAMP
created_at TIMESTAMP
```

Indexes:
- invitation_id
- guest_id
- viewed_at
- session_id

---

## 19.22 invitation_events_tracking

```sql
id BIGINT PK
invitation_id BIGINT FK invitations.id
guest_id BIGINT FK guests.id NULL
event_name VARCHAR(100)
metadata JSON NULL
ip_address_hash VARCHAR(255) NULL
user_agent TEXT NULL
created_at TIMESTAMP
```

event_name:
- open_invitation
- click_maps
- play_music
- pause_music
- submit_rsvp
- copy_bank_account
- share_whatsapp
- view_gallery

---

## 19.23 media

```sql
id BIGINT PK
user_id BIGINT FK users.id
invitation_id BIGINT FK invitations.id NULL
disk VARCHAR(50)
path VARCHAR(255)
thumbnail_path VARCHAR(255) NULL
mime_type VARCHAR(100)
size_bytes BIGINT
category VARCHAR(50)
metadata JSON NULL
created_at TIMESTAMP
updated_at TIMESTAMP
deleted_at TIMESTAMP NULL
```

category:
- avatar
- cover
- couple_photo
- gallery
- og_image
- music
- qr

---

## 19.24 contact_messages

```sql
id BIGINT PK
name VARCHAR(150)
email VARCHAR(150)
phone VARCHAR(30) NULL
message TEXT
status VARCHAR(50) DEFAULT 'new'
created_at TIMESTAMP
updated_at TIMESTAMP
```

---

## 19.25 audit_logs

```sql
id BIGINT PK
user_id BIGINT FK users.id NULL
action VARCHAR(150)
entity_type VARCHAR(100) NULL
entity_id BIGINT NULL
old_values JSON NULL
new_values JSON NULL
ip_address_hash VARCHAR(255) NULL
user_agent TEXT NULL
created_at TIMESTAMP
```

---

# 20. Laravel Model Relationships

## User
```php
User hasOne UserProfile
User hasMany Invitations
User hasMany Payments
User hasMany Subscriptions
User hasMany Media
```

## Plan
```php
Plan hasMany Subscriptions
Plan hasMany Templates as minimumPlan
```

## Subscription
```php
Subscription belongsTo User
Subscription belongsTo Plan
Subscription hasMany Payments
```

## Template
```php
Template belongsTo TemplateCategory
Template belongsTo Plan as minimumPlan
Template hasMany Invitations
```

## Invitation
```php
Invitation belongsTo User
Invitation belongsTo Template
Invitation hasOne InvitationCouple
Invitation hasMany InvitationEvent
Invitation hasMany InvitationStory
Invitation hasMany InvitationGallery
Invitation hasMany InvitationBankAccount
Invitation hasOne InvitationMusic
Invitation hasMany Guest
Invitation hasMany Rsvp
Invitation hasMany GuestbookMessage
Invitation hasMany InvitationView
Invitation hasMany InvitationEventTracking
```

---

# 21. Service Layer

Buat service class agar controller tidak gemuk.

## 21.1 AuthService
Responsibilities:
- Register user
- Complete onboarding
- Update profile
- Delete account

## 21.2 SubscriptionService
Responsibilities:
- Get active subscription
- Check plan feature
- Check usage limit
- Activate subscription
- Cancel subscription
- Expire subscription

Methods:
```php
getActiveSubscription(User $user)
canCreateInvitation(User $user): bool
canUseTemplate(User $user, Template $template): bool
canUploadMorePhotos(Invitation $invitation): bool
activate(User $user, Plan $plan, Payment $payment)
cancel(User $user)
```

## 21.3 PaymentService
Responsibilities:
- Create checkout
- Create payment link/token
- Handle payment status
- Verify webhook
- Idempotency

Methods:
```php
createCheckout(User $user, Plan $plan, string $period, ?Coupon $coupon)
markAsPaid(Payment $payment, array $payload)
markAsFailed(Payment $payment, array $payload)
```

## 21.4 MidtransPaymentGateway
Responsibilities:
- Create transaction
- Verify notification signature
- Parse transaction status

## 21.5 XenditPaymentGateway
Responsibilities:
- Create invoice/subscription
- Verify webhook token/signature
- Parse payment status

## 21.6 InvitationService
Responsibilities:
- Create invitation
- Duplicate invitation
- Publish/unpublish
- Update sections
- Validate ownership
- Apply template defaults

Methods:
```php
createFromTemplate(User $user, Template $template, array $data): Invitation
duplicate(Invitation $invitation): Invitation
publish(Invitation $invitation): void
unpublish(Invitation $invitation): void
updateBasicInfo(Invitation $invitation, array $data): void
```

## 21.7 TemplateService
Responsibilities:
- List templates by plan
- Check access
- Render template component key
- Manage default content

## 21.8 MediaService
Responsibilities:
- Upload image
- Compress image
- Delete image
- Generate thumbnail
- Check storage limit

## 21.9 AnalyticsService
Responsibilities:
- Track view
- Track event
- Generate summary
- Aggregate chart data

## 21.10 RsvpService
Responsibilities:
- Submit RSVP
- Approve/reject
- Export RSVP
- Send notification

---

# 22. Middleware

Buat middleware:

## 22.1 EnsureSubscriptionActive
Untuk route:
- create invitation
- publish invitation
- use premium template
- upload media

Jika subscription tidak aktif:
- redirect ke pricing/upgrade

## 22.2 EnsureInvitationOwner
Pastikan user hanya bisa edit undangan miliknya.

## 22.3 EnsureTemplateAccessible
Pastikan plan user boleh memakai template.

## 22.4 RateLimitPublicSubmission
Untuk RSVP dan guestbook.

## 22.5 TrackInvitationView
Untuk public invitation page.

## 22.6 EnsureAdmin
Untuk admin panel.

---

# 23. Policies

Gunakan Laravel Policies.

## InvitationPolicy
- view
- update
- delete
- publish
- duplicate
- viewAnalytics

## TemplatePolicy
- use
- preview

## RsvpPolicy
- view
- update
- delete
- export

## PaymentPolicy
- view

---

# 24. Validation Rules

## Slug Rule
- lowercase
- letters, numbers, dash
- unique in invitations
- max 150

## Image Rule
- jpg/jpeg/png/webp
- max size by config, default 2MB
- validate dimensions optional

## Music Rule
- mp3/m4a
- max 5MB MVP
- optional disable upload on basic plan

## RSVP Rule
- guest_count max setting
- phone required if setting enabled
- rate limit 5 submit per 10 minutes per IP

---

# 25. Subscription Feature Matrix

| Feature | Free | Basic | Premium | Business |
|---|---:|---:|---:|---:|
| Draft Invitation | 1 | 3 | 10 | 50 |
| Published Invitation | 0/1 with watermark | 1 | 5 | 30 |
| Basic Templates | Yes | Yes | Yes | Yes |
| Premium Templates | No | No | Yes | Yes |
| Remove Watermark | No | No | Yes | Yes |
| Gallery Limit | 3 | 5 | 20 | 100 |
| RSVP | Preview only | Yes | Yes | Yes |
| Guestbook | Preview only | Yes | Yes | Yes |
| Digital Gift | No | No | Yes | Yes |
| Music | No | Yes | Yes | Yes |
| Analytics | No | Basic | Basic | Advanced |
| Export RSVP | No | No | Yes | Yes |
| Guest Personal Link | No | No | Yes | Yes |
| Custom Branding | No | No | No | Yes |

---

# 26. Template System Design

## 26.1 Core Idea

Template bukan sekadar HTML statis. Template adalah React/Vue/Blade component yang menerima data invitation.

### Template Component Contract

Input:
```ts
type InvitationTemplateProps = {
  invitation: InvitationPublicPayload;
  guest?: GuestPayload;
  settings: ThemeSettings;
  onSubmitRsvp: Function;
  onTrackEvent: Function;
}
```

### Public Payload Example

```json
{
  "title": "The Wedding of Arga & Naya",
  "slug": "arga-naya",
  "couple": {
    "groom_short_name": "Arga",
    "bride_short_name": "Naya"
  },
  "events": [
    {
      "title": "Akad Nikah",
      "date": "2026-12-12",
      "start_time": "09:00",
      "venue_name": "Masjid Raya Al-Mashun"
    }
  ],
  "stories": [],
  "gallery": [],
  "bank_accounts": [],
  "music": {},
  "settings": {}
}
```

---

## 26.2 Template Rendering Strategy

### Option A: Server-rendered Blade templates
- Easier SEO
- Faster
- Less JS

### Option B: React/Inertia dynamic templates
- More animation
- Better UX
- Better for premium mobile templates

### Recommendation
Untuk public invitation premium:
- Gunakan React component via Inertia
- Semua template mobile-only
- Data di-pass dari Laravel controller

---

## 26.3 Mobile-Only Rule

Semua public invitation harus dibungkus:

```html
<div class="min-h-screen bg-black">
  <div class="mx-auto w-full max-w-[430px] min-h-screen overflow-hidden">
    <!-- template -->
  </div>
</div>
```

Artinya:
- Di HP: full width
- Di laptop: tetap ukuran HP di tengah
- Background luar bisa gelap/blur

---

## 26.4 Template Folder Structure

```txt
resources/js/Templates/
  Wedding/
    PremiumLuxuryMobileV1.jsx
    FloralSoftMobileV1.jsx
    IslamicGoldMobileV1.jsx
    BatakRoyalMobileV1.jsx
  Birthday/
    KidsColorfulMobileV1.jsx
  Corporate/
    ElegantEventMobileV1.jsx
```

Mapping database:
```txt
templates.component_key = "PremiumLuxuryMobileV1"
```

Template registry:
```js
const templateRegistry = {
  PremiumLuxuryMobileV1,
  FloralSoftMobileV1,
  IslamicGoldMobileV1,
  BatakRoyalMobileV1,
};
```

---

# 27. File Upload & Storage

## 27.1 Storage Disk

MVP:
```txt
local/public
```

Production:
```txt
S3 / Cloudflare R2 / DigitalOcean Spaces
```

## 27.2 Folder Structure

```txt
storage/app/public/
  users/{user_id}/avatar/
  invitations/{invitation_id}/cover/
  invitations/{invitation_id}/couple/
  invitations/{invitation_id}/gallery/
  invitations/{invitation_id}/music/
  invitations/{invitation_id}/gift/
```

## 27.3 Image Processing

Wajib:
- Resize image besar
- Convert ke webp optional
- Generate thumbnail
- Validate MIME real
- Remove EXIF metadata, optional

---

# 28. Payment Gateway Design

## 28.1 Rekomendasi Payment Untuk Indonesia

Pilihan awal:
1. Midtrans
2. Xendit

### Midtrans
Cocok untuk:
- Snap payment
- Payment redirect/pop-up
- Banyak metode pembayaran Indonesia
- Recurring untuk channel tertentu

### Xendit
Cocok untuk:
- Invoice API
- Subscription API
- Payment links
- Recurring model yang lebih fleksibel

### Rekomendasi MVP
Untuk MVP cepat:
```txt
Gunakan payment invoice/link manual renewal terlebih dahulu.
```

Artinya:
- User pilih plan
- Bayar
- Subscription aktif 1 bulan/1 tahun
- Saat expired, user bayar lagi
- Tidak wajib recurring otomatis di awal

Recurring bisa jadi fase 2.

---

## 28.2 Payment Flow Manual Subscription

```txt
User pilih plan
  -> Laravel create payment row pending
  -> Laravel create payment link/token gateway
  -> User bayar
  -> Gateway webhook
  -> Verify signature
  -> Mark payment paid
  -> Activate subscription
  -> Redirect success
```

---

## 28.3 Webhook Idempotency

Setiap webhook harus:
- Simpan ke payment_webhook_logs
- Cek gateway_transaction_id apakah sudah diproses
- Jika sudah, return 200
- Jika belum, proses
- Jika error, log error

Pseudo:
```php
public function handleMidtransWebhook(Request $request)
{
    $payload = $request->all();

    $log = PaymentWebhookLog::create([
        'gateway' => 'midtrans',
        'payload' => $payload,
        'signature_valid' => false,
    ]);

    if (!$this->midtrans->verifySignature($payload)) {
        $log->update(['processing_error' => 'Invalid signature']);
        return response()->json(['message' => 'invalid signature'], 403);
    }

    $log->update(['signature_valid' => true]);

    DB::transaction(function () use ($payload, $log) {
        $payment = Payment::where('gateway_order_id', $payload['order_id'])->lockForUpdate()->firstOrFail();

        if ($payment->status === 'paid') {
            $log->update(['processed' => true, 'processed_at' => now()]);
            return;
        }

        if ($this->midtrans->isPaid($payload)) {
            app(PaymentService::class)->markAsPaid($payment, $payload);
        }
    });

    return response()->json(['message' => 'ok']);
}
```

---

# 29. Notification System

## 29.1 Email Notifications

Gunakan Laravel Notification.

Events:
- User registered
- Payment paid
- Payment failed
- Subscription expiring
- RSVP submitted
- Contact message received

## 29.2 WhatsApp Notification, Fase Lanjutan

Bisa pakai:
- Wablas
- Fonnte
- Twilio WhatsApp
- Meta WhatsApp Cloud API

Use case:
- Notifikasi RSVP ke owner
- Reminder subscription expired
- Kirim link undangan ke tamu

---

# 30. Security Requirements

## 30.1 Auth Security
- Password hashed bcrypt/argon
- Rate limit login
- Email verification optional
- CSRF protection
- Session regeneration after login

## 30.2 File Upload Security
- Validate MIME
- Max file size
- Store outside public direct path if needed
- Prevent PHP upload execution
- Random filename
- Scan file optional

## 30.3 Public Form Security
- Honeypot
- Rate limit
- Optional captcha
- Sanitize message
- Escape output

## 30.4 Payment Security
- Verify webhook signature/token
- Do not trust frontend amount
- Amount always calculated server-side
- Store raw payload
- Idempotency
- Use DB transaction

## 30.5 Privacy
- Hash IP address
- Do not expose guest phone publicly
- User can delete RSVP/message
- User can unpublish invitation

---

# 31. Analytics Implementation

## 31.1 Track View

When public invitation opened:
- Generate session id cookie
- Hash IP
- Parse user agent
- Store view

Avoid duplicate spam:
- Unique view by invitation_id + session_id per day
- Total view can count every load

## 31.2 Track Event

Frontend call:
```js
trackEvent("open_invitation")
trackEvent("click_maps")
trackEvent("copy_bank_account")
trackEvent("submit_rsvp")
```

Backend:
```txt
POST /api/track/invitation-event
```

---

# 32. Suggested Laravel Folder Structure

```txt
app/
  Actions/
    Invitation/
    Payment/
    Subscription/
  Http/
    Controllers/
      Public/
      Dashboard/
      Admin/
      Webhook/
      Api/
    Middleware/
    Requests/
      Invitation/
      Payment/
      Rsvp/
  Models/
  Policies/
  Services/
    Payment/
      Contracts/
      Gateways/
    Invitation/
    Subscription/
    Analytics/
    Media/
  Notifications/
  Jobs/
  Events/
  Listeners/

resources/
  js/
    Pages/
      Public/
      Auth/
      Dashboard/
      Billing/
      Invitations/
      Settings/
    Components/
    Templates/
    Layouts/
  views/

database/
  migrations/
  seeders/
  factories/

routes/
  web.php
  api.php
  admin.php
```

---

# 33. Suggested React/Inertia Frontend Structure

```txt
resources/js/
  app.jsx
  Pages/
    Public/
      Landing.jsx
      Pricing.jsx
      Templates/
        Index.jsx
        Show.jsx
    Auth/
      Login.jsx
      Register.jsx
      ForgotPassword.jsx
      ResetPassword.jsx
      VerifyEmail.jsx
    Dashboard/
      Home.jsx
      Invitations/
        Index.jsx
        Create.jsx
        Edit.jsx
        Analytics.jsx
        Rsvps.jsx
        Guestbook.jsx
      Billing/
        Overview.jsx
        Checkout.jsx
        Invoices.jsx
      Settings/
        Profile.jsx
        Security.jsx
        Notifications.jsx
    PublicInvitation/
      Show.jsx
  Components/
    UI/
    Dashboard/
    InvitationEditor/
    Billing/
    TemplatePreview/
  Templates/
    Wedding/
      PremiumLuxuryMobileV1.jsx
      FloralSoftMobileV1.jsx
```

---

# 34. Invitation Editor Component Breakdown

```txt
InvitationEditorPage
  EditorLayout
    EditorSidebar
    EditorFormPanel
      BasicInfoForm
      CoupleForm
      EventForm
      StoryForm
      GalleryForm
      RsvpSettingsForm
      GiftSettingsForm
      MusicSettingsForm
      ThemeSettingsForm
      SeoSettingsForm
      PublishSettingsForm
    MobilePreviewPanel
      TemplateRenderer
```

## Editor UX
- Autosave setiap beberapa detik
- Manual save button
- Unsaved changes indicator
- Preview refresh setelah save/autosave
- Section progress indicator
- Warning jika required field belum lengkap

---

# 35. Autosave Design

Frontend:
- Debounce 800ms - 1500ms
- Send patch per section
- Show state:
  - Saving...
  - Saved
  - Error saving

Backend:
- Validate partial data
- Save JSON/settings
- Update related tables

Pseudo:
```js
const debouncedSave = debounce((section, payload) => {
  router.put(`/api/invitations/${id}/${section}`, payload, {
    preserveScroll: true,
  });
}, 1000);
```

---

# 36. MVP Roadmap

## Phase 0: Project Setup

Tasks:
- Setup Laravel
- Setup Inertia React
- Setup Tailwind
- Setup auth
- Setup database
- Setup Docker
- Setup Filament admin
- Setup storage link
- Setup queue/redis optional

Deliverable:
- User bisa register/login
- Dashboard kosong bisa diakses

---

## Phase 1: Core SaaS Auth & Plan

Tasks:
- Create plans table
- Seed Free, Basic, Premium, Business
- Subscription table
- Middleware subscription
- Pricing page
- Billing page basic
- Manual admin assign plan

Deliverable:
- User punya plan
- Sistem bisa cek limit plan

---

## Phase 2: Template Catalog

Tasks:
- Template categories
- Templates table
- Template listing public
- Template detail
- Template seed data
- Template access by plan
- Mobile preview modal

Deliverable:
- User bisa lihat template
- User hanya bisa pakai template sesuai plan

---

## Phase 3: Invitation CRUD

Tasks:
- Create invitation from template
- Invitation list
- Edit basic info
- Publish/unpublish
- Delete/restore
- Duplicate invitation
- Slug validation

Deliverable:
- User bisa membuat draft undangan

---

## Phase 4: Invitation Editor

Tasks:
- Couple form
- Event form
- Story form
- Gallery upload
- Gift form
- Music form
- RSVP settings
- Theme settings
- Preview panel

Deliverable:
- User bisa mengisi konten undangan lengkap

---

## Phase 5: Public Invitation

Tasks:
- Public route `/i/{slug}`
- Render template by component_key
- Mobile-only layout
- Opening animation
- Countdown
- Maps button
- Music toggle
- Gallery
- RSVP form
- Guestbook form
- Digital gift

Deliverable:
- Link undangan bisa dibagikan

---

## Phase 6: Payment Integration

Tasks:
- Checkout page
- Payment table
- Create payment link/token
- Webhook endpoint
- Activate subscription after paid
- Payment success/failed/pending page
- Invoice list

Deliverable:
- User bisa subscribe berbayar

---

## Phase 7: Analytics

Tasks:
- Track page views
- Track public events
- Analytics summary
- Charts
- RSVP analytics
- Export RSVP

Deliverable:
- User bisa melihat performa undangan

---

## Phase 8: Admin Panel

Tasks:
- Admin dashboard
- Manage users
- Manage plans
- Manage templates
- Manage payments
- Manage invitations
- Manage coupons
- View contact messages

Deliverable:
- Owner bisa mengelola SaaS

---

## Phase 9: Polish & Production

Tasks:
- SEO
- Performance optimization
- Image compression
- Queue emails
- Error logging
- Backup
- Rate limiting
- Security hardening
- Landing page polish
- Payment retry
- Subscription expiry scheduler

Deliverable:
- Siap launching public beta

---

# 37. MVP Scope Recommendation

Agar cepat launching, jangan langsung buat semua.

## MVP Wajib
1. Register/login
2. Pricing page
3. Plan/subscription manual
4. Template catalog
5. Create invitation
6. Editor basic
7. Upload gallery
8. Public invitation
9. RSVP
10. Payment gateway
11. Basic analytics
12. Admin template/user/payment

## Tunda Dulu
1. Custom domain
2. Reseller panel
3. Drag & drop builder
4. AI generated love story
5. WhatsApp automation
6. Advanced geolocation analytics
7. Recurring auto-charge
8. Multi-language
9. 2FA
10. Team management

---

# 38. Cron/Scheduler Jobs

Laravel scheduler:

```txt
Every day 00:05:
- expire subscriptions
- unpublish expired invitations optional
- send subscription expiry reminders

Every hour:
- check pending payments expired
- cleanup temporary uploads

Every week:
- aggregate analytics
- cleanup old webhook logs, optional
```

Commands:
```php
subscriptions:expire
payments:expire-pending
media:cleanup-temp
analytics:aggregate
```

---

# 39. Queue Jobs

```txt
SendVerificationEmail
SendPaymentSuccessEmail
SendPaymentFailedEmail
SendRsvpNotification
ProcessUploadedImage
GenerateThumbnail
ExportRsvpCsv
SendSubscriptionExpiringReminder
```

---

# 40. Environment Variables

```env
APP_NAME="InviteLux"
APP_URL=https://invitelux.id

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=invitelux
DB_USERNAME=root
DB_PASSWORD=

CACHE_STORE=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=database

FILESYSTEM_DISK=public

MIDTRANS_SERVER_KEY=
MIDTRANS_CLIENT_KEY=
MIDTRANS_IS_PRODUCTION=false
MIDTRANS_MERCHANT_ID=

XENDIT_SECRET_KEY=
XENDIT_WEBHOOK_TOKEN=

MAIL_MAILER=smtp
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_FROM_ADDRESS=no-reply@invitelux.id
MAIL_FROM_NAME="${APP_NAME}"
```

---

# 41. Initial Seeder Data

## Plans
- Free Trial
- Basic
- Premium
- Business

## Categories
- Luxury
- Minimalist
- Floral
- Islamic
- Traditional
- Birthday
- Corporate

## Templates
- Premium Luxury Mobile V1
- Floral Soft Mobile V1
- Islamic Gold Mobile V1
- Batak Royal Mobile V1
- Minimal Clean Mobile V1

## Admin User
- name: Admin
- email: admin@example.com
- is_admin: true

---

# 42. Example User Stories

## User Story 1: Register
Sebagai pengunjung, saya ingin membuat akun agar bisa membuat undangan online.

Acceptance Criteria:
- User bisa submit register form
- Email harus unik
- Password minimal 8 karakter
- Setelah register user masuk dashboard/onboarding

## User Story 2: Subscribe
Sebagai user, saya ingin membeli paket Premium agar bisa memakai template premium.

Acceptance Criteria:
- User pilih paket
- Sistem membuat payment
- User diarahkan ke payment gateway
- Setelah payment paid, subscription aktif
- User bisa pakai template premium

## User Story 3: Create Invitation
Sebagai user premium, saya ingin memilih template dan membuat undangan.

Acceptance Criteria:
- User pilih template
- Sistem cek akses plan
- Sistem membuat draft invitation
- User diarahkan ke editor

## User Story 4: Edit Invitation
Sebagai user, saya ingin mengisi data pasangan, acara, galeri, dan RSVP.

Acceptance Criteria:
- Semua data bisa disimpan
- Preview update
- Data tidak hilang setelah refresh
- Validasi tampil jelas

## User Story 5: Publish Invitation
Sebagai user, saya ingin publish undangan agar bisa membagikan link.

Acceptance Criteria:
- Slug unik
- Required field valid
- Status menjadi published
- Public URL aktif

## User Story 6: Guest RSVP
Sebagai tamu, saya ingin mengisi RSVP di halaman undangan.

Acceptance Criteria:
- Form bisa disubmit
- Owner bisa melihat data RSVP
- RSVP count update di dashboard

## User Story 7: Analytics
Sebagai user, saya ingin melihat jumlah views dan RSVP undangan saya.

Acceptance Criteria:
- Views tercatat
- RSVP chart tampil
- Data hanya untuk invitation milik user

---

# 43. Acceptance Criteria Global

Aplikasi dianggap MVP selesai jika:

1. User bisa register dan login.
2. User bisa melihat pricing.
3. User bisa subscribe/membayar.
4. Subscription aktif setelah payment paid.
5. User bisa melihat katalog template.
6. User bisa membuat undangan dari template.
7. User bisa mengedit data undangan.
8. User bisa upload foto.
9. User bisa publish undangan.
10. Public invitation bisa dibuka via slug.
11. Tamu bisa RSVP.
12. User bisa melihat analytics dasar.
13. Admin bisa manage user, template, plan, payment.
14. Semua public invitation tampil mobile-only.
15. Webhook payment aman dan idempotent.
16. Ada validasi limit berdasarkan plan.

---

# 44. Testing Plan

## 44.1 Unit Test
- SubscriptionService
- PaymentService
- InvitationService
- Template access
- Plan limit
- Slug generation

## 44.2 Feature Test
- Register/login
- Create invitation
- Publish invitation
- Submit RSVP
- Payment webhook paid
- Payment webhook duplicate
- Upgrade plan
- Access premium template denied/allowed

## 44.3 Browser Test
- Landing page
- Editor form
- Public invitation mobile
- Checkout flow

## 44.4 Security Test
- User cannot edit other user's invitation
- User cannot access premium template without plan
- Webhook invalid signature rejected
- File upload rejects invalid MIME
- RSVP rate limit works

---

# 45. Performance Requirements

## Public Invitation
Target:
- First load under 3 seconds on mobile 4G
- Images lazy loaded
- CSS/JS optimized
- Use compressed images
- Avoid huge animation libraries if not needed

## Dashboard
Target:
- List invitations paginated
- Analytics query optimized
- Use cache for summary

## Database
Indexes required:
- invitations.slug
- invitations.user_id
- rsvps.invitation_id
- invitation_views.invitation_id + viewed_at
- payments.gateway_order_id
- subscriptions.user_id + status

---

# 46. Launch Checklist

## Technical
- Production env configured
- Payment gateway production keys
- Webhook URL registered
- HTTPS active
- Queue worker running
- Scheduler running
- Storage linked
- Backup configured
- Error tracking configured
- Admin account secured

## Product
- At least 5 templates ready
- Pricing final
- Terms/privacy ready
- Landing page ready
- FAQ ready
- Contact support ready

## Marketing
- Instagram/TikTok account
- Demo invitations
- Promo code launch
- Tutorial video
- WhatsApp support link
- Affiliate/reseller waitlist

---

# 47. Future Features

## 47.1 AI Features
- AI generate love story
- AI suggest theme color
- AI generate wedding quote
- AI generate WhatsApp invitation text
- AI caption for Instagram
- AI compress/crop image automatically

## 47.2 Reseller Panel
- Reseller can create client invitations
- White label
- Custom pricing
- Commission tracking
- Client workspace

## 47.3 WhatsApp Automation
- Import guest list
- Send invitation link
- Reminder H-1
- RSVP reminder
- Thank you message

## 47.4 Custom Domain
- User can use domain sendiri
- DNS verification
- SSL provisioning

## 47.5 Advanced Builder
- Drag & drop section
- Reorder section
- Hide/show section
- Custom fonts
- Custom animation
- Custom CSS for business

## 47.6 Multi Event Types
- Birthday
- Khitan
- Corporate event
- Seminar
- Graduation
- Church event
- Islamic event

---

# 48. Recommended Development Order For AI Agent

Ikuti urutan ini agar AI agent tidak lompat-lompat:

1. Setup Laravel + Inertia React + Tailwind.
2. Setup auth register/login/forgot password.
3. Create migrations for users, plans, subscriptions, templates, invitations.
4. Create seeders for plans and templates.
5. Build landing page, pricing page, template page.
6. Build dashboard layout.
7. Build invitation CRUD.
8. Build invitation editor basic.
9. Build public invitation renderer.
10. Add RSVP and guestbook.
11. Add media upload.
12. Add payment gateway abstraction.
13. Add webhook handler.
14. Add subscription activation.
15. Add analytics tracking.
16. Add admin panel with Filament.
17. Add tests.
18. Polish UI and mobile performance.
19. Deploy staging.
20. Deploy production.

---

# 49. Important Rules For AI Agent

Saat membangun project ini:

1. Jangan hardcode plan limit di frontend.
   - Semua limit harus dari backend/database.

2. Jangan percaya amount dari frontend.
   - Harga harus dihitung dari plan di backend.

3. Jangan expose data tamu sensitif.
   - Phone/email tamu hanya untuk owner.

4. Jangan langsung delete data penting.
   - Gunakan soft delete untuk invitations, media, users.

5. Semua public invitation harus mobile-only.
   - Max width 430px dan centered.

6. Semua upload harus divalidasi.
   - Jangan percaya extension file.

7. Semua webhook payment harus idempotent.
   - Duplicate webhook tidak boleh membuat subscription double.

8. Semua akses edit harus check ownership.
   - User A tidak boleh edit undangan User B.

9. Semua fitur premium harus dicek di backend.
   - Frontend hanya untuk UX, bukan security.

10. Public RSVP harus rate limited.
    - Hindari spam.

---

# 50. References / External Docs To Check During Implementation

- Laravel official documentation: https://laravel.com/docs
- Laravel billing/Cashier documentation: https://laravel.com/docs/billing
- Midtrans documentation: https://docs.midtrans.com
- Midtrans recurring payment: https://midtrans.com/features/recurring-payment
- Xendit subscriptions documentation: https://docs.xendit.co/docs/subscriptions-overview
- Xendit recurring plans API: https://docs.xendit.co/apidocs/create-recurring-plan
- Filament admin panel: https://filamentphp.com
- Inertia.js: https://inertiajs.com
- Tailwind CSS: https://tailwindcss.com

---

# 51. Final Recommendation

Untuk versi pertama, buat sebagai:

```txt
Laravel Monolith + Inertia React + Tailwind + Filament + MySQL/PostgreSQL + Redis
```

Prioritas pertama bukan fitur terlalu banyak, tetapi:
1. Template premium mobile-only yang terlihat mahal.
2. Editor form yang mudah.
3. Payment dan subscription berjalan stabil.
4. Public invitation cepat dibuka.
5. Dashboard sederhana tapi jelas.

Produk ini bisa mulai dijual meskipun hanya punya 5 template premium, selama desainnya bagus dan flow create sampai publish sangat mudah.

