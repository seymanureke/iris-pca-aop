# Iris Veri Seti Üzerinde AOP Destekli PCA Analizi (`iris-pca-aop`)

Bu proje, **Iris çiçek veri seti** üzerinde **Temel Bileşenler Analizi (Principal Component Analysis - PCA)** uygulayarak 4 boyutlu öznitelik uzayını 2 boyutlu temel bileşen uzayına indirgeyen ve tüm veri işleme yaşam döngüsünü **Cephe Yönelimli Programlama (Aspect-Oriented Programming - AOP)** mimarisiyle izleyen bir Java uygulamasıdır.

Proje kapsamında iş mantığı (`core`) ile kesişen ilgiler (`aspect`) birbirinden tamamen izole edilmiş; metot çağrılarının zamanlaması, girdi doğrulama kontrolleri, işlem adımlarının loglanması, hata yönetimi ve performans metriklerinin toplanması **AspectJ** derleme zamanı dokuma (*compile-time weaving*) mekanizması ile gerçekleştirilmiştir.

---

## 👥 Proje Ekibi ve Görev Dağılımı

* **Bera Nur Tursun**
  * Proje mimarisinin kurgulanması ve Java 17 / AspectJ Maven yapılandırması (`pom.xml`)
  * Veri yükleme ve Z-Score standardizasyon modülü (`IrisDataLoader.java`)
  * Kovaryans matrisi, özdeğer/özvektör ayrışımı ve PCA boyut indirgeme modülü (`PcaAnalyzer.java`)
  * 2D PCA saçılım grafiği oluşturma ve dışa aktarma modülü (`PcaVisualizer.java`)
  * Uçtan uca uygulama akışı ve AOP doğrulama senaryosu (`Main.java`)
* **Şeyma Nur Eke**
  * İşlem adımlarının loglanması ve merkezi hata yakalama katmanı (`LoggingAndErrorAspect.java`)
  * Veri doğrulama ve parametre bütünlüğü kontrolleri (`ValidationAspect.java`)
  * Metot çağrılarının zamanlama ölçümü ve performans metrikleri katmanı (`MonitoringAspect.java`)
  * Proje dokümantasyonu (`README.md`)

---

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

| Teknoloji / Kütüphane | Sürüm | Kullanım Amacı |
| :--- | :---: | :--- |
| **Java (JDK)** | 17 | Ana programlama dili |
| **Apache Maven** | 3.x | Bağımlılık yönetimi ve proje derleme altyapısı |
| **AspectJ (`aspectjrt` & `aspectjweaver`)** | 1.9.22 | AOP notasyonları ve bytecode dokuma altyapısı |
| **AspectJ Maven Plugin (`dev.aspectj`)** | 1.14 | Java 17 uyumlu derleme zamanı dokuma (*compile-time weaving*) |
| **Apache Commons Math3** | 3.6.1 | Kovaryans matrisi ve özdeğer/özvektör (`EigenDecomposition`) hesaplamaları |
| **XChart** | 3.8.8 | İndirgenmiş 2D bileşenlerin saçılım grafiği (`.png`) olarak görselleştirilmesi |

---

## 📂 Proje Dizin Yapısı

```text
iris-pca-aop/
├── pom.xml                                        # Maven bağımlılıkları ve AspectJ derleme ayarları
├── README.md                                      # Proje dokümantasyonu
├── outputs/
│   └── iris_pca_2d.png                            # PCA sonrası üretilen 2D saçılım grafiği
└── src/
    └── main/
        └── java/
            └── com/
                └── irispca/
                    ├── Main.java                  # Ana uygulama giriş noktası ve senaryo yönetimi
                    ├── core/                      # İş Mantığı Katmanı (AOP bağımlılığı içermez)
                    │   ├── IrisDataLoader.java    # Veri yükleme ve Z-Score standardizasyonu
                    │   ├── PcaAnalyzer.java       # Kovaryans, özdeğer ayrışımı ve boyut indirgeme
                    │   └── PcaVisualizer.java     # XChart ile 2D görselleştirme
                    └── aspect/                    # Kesişen İlgiler Katmanı (AOP)
                        ├── LoggingAndErrorAspect.java  # @Before, @AfterReturning ve @AfterThrowing logları
                        ├── ValidationAspect.java       # Girdi matrisi ve parametre doğrulama kontrolleri
                        └── MonitoringAspect.java       # @Around ile nanosaniye/milisaniye süre ölçümü
