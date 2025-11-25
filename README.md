

---

# 🚀 C++ Uzmanlaşma ve Görüntü İşleme Yol Haritası

## 🎯 Bölüm I: C++ Temelleri ve İleri Hafıza Yönetimi

Bu aşama, tüm ileri C++ konularının temelini oluşturur. Özellikle **RAII** ve **Pointers** kavramlarına derinlemesine odaklanılmalıdır.

| Durum | Konu | Açıklama |
| :---: | :--- | :--- |
| ⬜ | **Pointers** (İşaretçiler) | Ham işaretçiler, bellek adresleme ve pointer aritmetiği. |
| ⬜ | **Sınıf Özellikleri (OOP)** | Kapsülleme, Kalıtım (Inheritance), Polimorfizm, Sanal Fonksiyonlar. |
| ⬜ | **Operator Overloading** | Sınıfınız için operatörlerin (`+`, `<<`, vb.) özelleştirilmesi. |
| ⬜ | **`explicit` / Converting Constructor** | Tip dönüşümlerini (conversion) kontrol etme. |
| ⬜ | **`friend` Declarations** | Sınıf üyelerine erişim istisnaları. |
| ⬜ | **RAII (Resource Acquisition Is Initialization)** | Kaynak yönetimi felsefesi ve garantili kaynak temizliği. |
| ⬜ | **Temporary Object / Copy Elision** | Geçici nesne ömrü ve derleyici optimizasyonları. |
| ⬜ | **Initializer List** (`std::initializer_list`) | Konteynerlerin ve sınıfların kolay başlatılması. |

---

## 🛠️ Bölüm II: Modern C++ Özellikleri ve STL Temelleri

Bu bölüm, C++11 sonrası gelen, kod güvenliğini ve okunabilirliğini büyük ölçüde artıran Modern C++ araçlarına odaklanır.

| Durum | Konu | Açıklama |
| :---: | :--- | :--- |
| ⬜ | **`auto`** | Otomatik tip çıkarımı (type deduction) ve genel kodlama. |
| ⬜ | **Smart Pointers** | `std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`. (Bellek sızıntılarını önleme.) |
| ⬜ | **Lambda İfadeleri** | Anonim fonksiyonlar ve yakalama listesi (closure). |
| ⬜ | **`try-catch`** | İstisna yönetimi ve hata güvenliği. |
| ⬜ | **`std::string`** | Temel string işlemleri. |
| ⬜ | **Composition** | Kalıtıma alternatif olarak nesne oluşturma (Has-A ilişkisi). |
| ⬜ | **`mutable`** | Const metotlar içinde üye değişkeni değiştirme yeteneği. |

---

## 💻 Bölüm III: STL Konteynerler, Algoritmalar ve İleri Şablonlar

STL'nin derinlemesine anlaşılması ve genel programlama becerisinin geliştirilmesi.

| Durum | Konu | Açıklama |
| :---: | :--- | :--- |
| ⬜ | **Konteynerler** | `std::vector`, `std::list`, `std::unordered_map`, `std::unordered_set` (Performans kıyaslamaları dahil). |
| ⬜ | **STL Algorithm, Iterator, Memory** | Genel algoritmalar (`std::sort`, `std::find`), iteratör türleri ve bellek fonksiyonları. |
| ⬜ | **Template (Şablon)** | Fonksiyon ve sınıf şablonları, şablon özelleştirmeleri (Generic Programming). |
| ⬜ | **Concepts (Kavramlar)** | **(C++20)** Şablonlara kısıtlama getirme. (Eklendi) |

---

## 💡 Bölüm IV: Uzmanlık ve Entegrasyon

Performans ve uzmanlık gerektiren son aşama konuları.

| Durum | Konu | Açıklama |
| :---: | :--- | :--- |
| ⬜ | **Gelişmiş Tip Güvenliği** | `std::function`, `std::optional`, `std::variant`, `std::string_view`. |
| ⬜ | **Concurrency & Threading** | `std::thread`, `std::mutex`, `std::async`. (Çok çekirdekli sistemler.) (Eklendi) |
| ⬜ | **Number Class** | Yüksek hassasiyetli veya karmaşık sayı hesaplamaları. |
| ⬜ | **OpenCV C++** | Görüntü İşleme kütüphanesi ve uygulamaları. |
| ⬜ | **Pybind11** | C++ kodunu Python'a bağlayarak optimizasyon. |

---
