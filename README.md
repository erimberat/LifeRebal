# LifeRebal

Dinamik makro bütçeleme ve yeniden dengeleme (rebalancing) mantığına dayalı, C++ çekirdekli beslenme ve yaşam dengesi uygulaması.

## Mimari Yaklaşım
- **Çekirdek Motor (`liferebal_core`):** Platformdan bağımsız Modern C++ kütüphanesi (BMR/TDEE, fizyolojik güvenlik sınırları, dinamik öğün yeniden dengeleme, SQLite veri katmanı ve kısıtlı öğün optimizasyonu).
- **Mobil Arayüz:** C++ çekirdeğine Android NDK / JNI köprüsü üzerinden bağlanan ince Java arayüzü.

## Yol Haritası
- [ ] **Hafta 1:** CMake iskeleti, fizyolojik hesaplama motoru ve güvenlik sınırları
- [ ] **Hafta 2:** Dinamik makro bütçeleme, rebalancing motoru ve CLI aracı
- [ ] **Hafta 3–4:** SQLite veritabanı, porsiyon modeli ve RAII katmanı
- [ ] **Hafta 5:** Kısıtlı otomatik öğün optimizasyon motoru
- [ ] **Hafta 6–7:** Android NDK / JNI köprüsü ve ince Java arayüzü
- [ ] **Hafta 8:** Canlı kullanım testi, bellek denetimi ve v1.0