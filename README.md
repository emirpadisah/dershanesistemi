# Dershane Otomasyonu (Exam Analytics System)

Modern dershaneler için geliştirilecek **deneme analizi ve performans takip sistemi**.

Bu proje; öğrencilerin deneme sonuçlarını analiz ederek **öğrenci, sınıf ve kurum seviyesinde başarı analizleri** üretmeyi amaçlayan bir web uygulamasıdır.

Sistem özellikle:

* Deneme sonuçlarının detaylı analizi
* Konu bazlı başarı ölçümü
* Öğrenci gelişim takibi
* Sınıf ve kurum karşılaştırmaları
* AI destekli analiz ve öneriler

gibi özellikleri sağlayacaktır.

---

# Proje Amaçları

Bu sistemin amacı:

* Deneme sonuçlarını **veriye dayalı analiz etmek**
* Öğrencilerin **zayıf konularını tespit etmek**
* Öğretmenlere **müdahale ve etüt önerileri sunmak**
* Kurum yöneticilerine **genel başarı analizleri göstermek**
* Öğrencilerin **gelişimlerini takip edebilmesini sağlamak**

---

# Teknoloji Yığını

Proje aşağıdaki teknolojiler kullanılarak geliştirilecektir:

**Frontend**

* Next.js
* React

**Backend**

* Node.js
* Next.js API Routes / Route Handlers

**Database**

* MongoDB

**ODM**

* Mongoose

**AI (Opsiyonel)**

* LLM tabanlı analiz servisi

---

# Planlanan Özellikler

## Deneme ve Sınav Analizi

* Deneme analizi
* TYT / AYT / LGS / YDT sınav türleri
* Doğru / yanlış analizi
* Konu temelli analiz
* Konu başarı oranı
* Deneme zorluk analizi
* Zorluk bazlı başarı oranı
* Deneme temelli konu analizi
* Isı haritası (Heatmap)

---

## Öğrenci Gelişim Takibi

* Öğrenci deneme geçmişi
* Konu bazlı başarı analizi
* **Gelişim grafiği**
* **Trend analizi**
* Hedef simülasyonu
* Süre analizi (opsiyonel)

---

## Karşılaştırma Sistemleri

* Sınıf başarı oranı
* Kurum başarı oranı
* Öğrencinin sınıf ortalaması ile karşılaştırılması
* Öğrencinin kurum ortalaması ile karşılaştırılması
* **Sınıf Leaderboard**
* **Kurum Leaderboard**

---

## Planlama ve Takip

* Ders çalışma programı planlama
* Devamsızlık kontrolü
* Öğretmenler için etüt önerisi

---

## AI Destekli Analiz

AI sistemi aşağıdaki alanlarda kullanılabilir:

* Deneme sonrası kısa analiz özeti
* Öğrencinin zayıf konularına göre çalışma önerileri
* Öğretmenlere etüt önerisi

AI çıktıları **öneri niteliğinde olacaktır**.

---

# Kullanıcı Roller

Sistem üç ana kullanıcı rolüne sahip olacaktır.

## Öğrenci

Öğrenciler:

* Kendi deneme sonuçlarını görebilir
* Konu bazlı başarılarını inceleyebilir
* Gelişim grafiğini takip edebilir
* Sınıf ve kurum ortalamalarıyla karşılaştırma yapabilir
* Leaderboard sıralamalarını görebilir

---

## Öğretmen

Öğretmenler:

* Sınıflarındaki öğrencilerin analizlerini inceleyebilir
* Deneme sonuçlarını görüntüleyebilir
* Sınıf başarı analizlerini görebilir
* Etüt önerilerini inceleyebilir

---

## Yönetici

Yöneticiler:

* Kurum genel analizlerini görebilir
* Sınıf bazlı başarı oranlarını inceleyebilir
* Kurum başarı istatistiklerini görüntüleyebilir

---

# Önerilen Proje Yapısı

```
src
 ├ app
 │ ├ api
 │ ├ dashboard
 │ ├ student
 │ ├ teacher
 │ └ admin
 │
 ├ components
 │
 ├ models
 │ ├ User
 │ ├ Student
 │ ├ Exam
 │ ├ ExamResult
 │
 ├ services
 │ ├ examAnalysis
 │ ├ leaderboard
 │ ├ trendAnalysis
 │
 └ lib
   ├ db
   └ ai
```

---

# Planlanan Veri Modelleri

## User

* id
* name
* email
* role (admin / teacher / student)

## Student

* id
* name
* class
* school
* grade

## Exam

* id
* examType
* date
* difficulty

## ExamResult

* id
* studentId
* examId
* subjectResults
* topicResults

---

# Gelecek Geliştirmeler

Planlanan ek geliştirmeler:

* CSV / Excel deneme sonucu yükleme
* PDF analiz raporları
* daha gelişmiş AI analizleri
* mobil uyumlu dashboard
* performans optimizasyonları

---

# Proje Durumu

Bu proje şu anda **tasarım ve planlama aşamasındadır**.

Henüz geliştirme başlamamıştır.
