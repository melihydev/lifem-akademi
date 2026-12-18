# Lifem Akademi

YKS'ye hazırlanan öğrenciler ve koçları için çalışma takip platformu. Koç günlük programı hazırlar, öğrenci yaptıklarını işaretler ve sonuçlarını girer, deneme netleri grafikte izlenir.

**Canlı site:** [lifemakademi.com](https://lifemakademi.com)

> Bu depo projenin tanıtımıdır. Kaynak kodu kapalıdır ve burada yer almaz.
> Ekran görüntülerindeki isimler ve veriler uydurmadır.

![Koçun genel bakış ekranı](ekranlar/koc-genel-bakis.png)

## Neler yapıyor?

**Koç**
- Kendi referans koduyla gelen öğrencileri onaylar ya da reddeder.
- Güne ya da bütün haftaya konu, soru ve deneme görevi ekler.
- Kimin neyi tamamladığını ve neyin eksik kaldığını tek ekranda görür.
- Net hedeflerini ve haftalık görüşme günlerini takip eder.

**Öğrenci**
- O günün görevlerini görür, tamamladığını işaretler.
- Doğru, yanlış ve boş sayılarını girer.
- TYT, AYT ve branş denemelerini kaydeder, net gelişimini grafikte izler.
- Günlük programını defter sayfası görünümünde resim olarak indirir.

**Yönetici**
- Koç hesabı açar, üyeleri yönetir.
- Şifresini unutanlar için süreli bağlantı üretir. Kimsenin şifresini göremez.

## Ekranlar

| Net gelişimi | Görüşme takvimi |
|---|---|
| ![Deneme netlerinin grafiği](ekranlar/net-gelisimi.png) | ![Aylık görüşme takvimi](ekranlar/takvim.png) |

| Öğrencinin günü (telefon) | İndirilen program |
|---|---|
| <img src="ekranlar/ogrenci-bugun.png" alt="Öğrencinin günlük görevleri" width="260"> | ![Defter görünümünde günlük program](ekranlar/defter.png) |

## Teknik yapı

- **Arka plan:** PHP 8, framework yok
- **Veritabanı:** MySQL / MariaDB
- **Arayüz:** HTML, CSS ve sade JavaScript. Telefona uyumlu, koyu modu var, dışarıdan kütüphane yüklemez.
- **Yayın:** Paylaşımlı hosting, derleme adımı yok
- **Test:** Üyelik, yetki, program ve denemeler için 300'den fazla otomatik kontrol

## Öne çıkan kararlar

| Sorun | Seçim | Neden |
|---|---|---|
| Site paylaşımlı hosting'de çalışacak | Framework'süz PHP | Sunucuda kurulum ya da derleme gerektirmiyor |
| Kayıt olan herkes bir koçun öğrencisi görünmemeli | Referans kodu ve koç onayı | Kod başkasının eline geçse de son sözü koç söylüyor |
| Koç başka koçun öğrencisini görmemeli | Yetki her istekte sunucuda kontrol ediliyor | Adresteki numarayı değiştirmek erişim sağlamıyor |
| Unutulan şifre güvenle yenilenmeli | Süreli bağlantı, veritabanında yalnızca özeti duruyor | Yönetici kimsenin şifresini öğrenmiyor |
| Silinen görev, girilen sonucu da götürürdü | Sonuç geçmişte saklanıyor | Koç eski çalışmaları izleyebiliyor |
| Gereksiz kişisel veri toplanmamalı | Telefon ve doğum tarihi istenmiyor | İhtiyaç duyulmayan veri tutulmuyor |

## Nasıl geliştirildi?

Ürün fikri, ekran kararları ve canlı denemeler bana ait. Kodu, yönlendirdiğim yapay zekâ ajanları yazdı.

## Sırada ne var?

- Koç ve öğrenci ekranlarının sayfa yenilemeden güncellenmesi
- YKS için tahmini puan ve sıralama hesaplama
- Geçen haftanın programını kopyalama

## Haklar

© 2026 Abdullah Melih Yılmaz. Tüm hakları saklıdır. Metin ve görseller izinsiz kullanılamaz.
