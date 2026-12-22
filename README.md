# Yemekhane Otomasyonu

Docker Compose üzerinde çalışan; **Flask**, **MySQL 8.4 (Primary-Replica)**, **Redis**, **Apache** ve **HTML/CSS/JS** arayüzünden oluşan web tabanlı yemekhane otomasyon sistemi.

## Mimari ve Teknolojiler

- **Backend:** Python, Flask, Gunicorn, PyMySQL, bcrypt
- **Veritabanı:** MySQL 8.4 (GTID tabanlı Primary-Replica okuma/yazma ayrımı)
- **Önbellek & Oturum:** Redis (menü önbelleği ve oturum yönetimi)
- **Web Sunucusu & Arayüz:** Apache HTTP Server, HTML5, CSS3, JavaScript
- **Konteynerizasyon:** Docker & Docker Compose

## Özellikler

- **Kimlik Yönetimi:** Kayıt, giriş ve `bcrypt` ile güvenli parola doğrulama
- **Menü Yönetimi:** Günlük yemek listesi görüntüleme ve Redis önbellekleme
- **Rezervasyon & Bakiye:** Öğün rezervasyonu oluşturma, bakiye yükleme ve işlem takibi
- **Değerlendirme:** Yemek ve hizmet değerlendirme sistemi
- **Yönetici Paneli:** Menü, kullanıcı ve sistem yönetimi

## Kurulum ve Çalıştırma

```bash
docker compose up -d
```

Servislerin durumunu kontrol etmek için:

```bash
docker compose ps -a
```

Veritabanını sıfırlayıp yeniden başlatmak için:

```bash
docker compose down -v
docker compose up -d
```
