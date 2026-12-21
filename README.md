# Lifem Akademi

YKS'ye hazırlanan öğrenciler ve koçları için çalışma takip platformu. Koç günlük programı hazırlar, öğrenci yaptıklarını işaretler ve sonuçlarını girer, deneme netleri grafikte izlenir.

**Canlı site:** [lifemakademi.com](https://lifemakademi.com)

> Bu depo projenin tanıtımıdır. Kaynak kodu kapalıdır ve burada yer almaz.
> Ekran görüntülerindeki isimler ve veriler uydurmadır.

![Koçun genel bakış ekranı](ekranlar/koc-genel-bakis.png)

## Neler yapıyor?

**Koç**
- Kendi referans koduyla gelen öğrencileri onaylar ya da reddeder.
- Güne ya da bütün haftaya konu, soru ve deneme görevi ekler. Görev adını yazarken kendi önceki görevlerinden öneri çıkar.
- Kimin neyi tamamladığını ve neyin eksik kaldığını tek ekranda görür.
- Net hedeflerini ve haftalık görüşme günlerini takip eder. Öğrencinin haftası görüşme gününden başlar, isterse pazartesiye çevirir.
- Haftanın programını sonraki haftaya ya da başka bir öğrenciye kopyalar.
- Görev verilen son 3 günde hiçbir şey yapmayan öğrenci için "Takip et" uyarısı alır.
- Ana sayfada her öğrencinin haftalık ilerlemesini görür, geride kalan üstte çıkar.
- YouTube oynatma listesinin bağlantısını ekler, videolar adı, kapak resmi ve süresiyle kendiliğinden gelir. Sıradaki videoyu tek dokunuşla öğrencinin gününe koyar. İsterse listedeki Short'ları gizler.
- Göreve açıklama ve bağlantı ekler. Öğrencilerin "yapamadım" notlarını ana sayfada toplu görür.
- Gününden sonra yapılan görevi "geç tamamlandı" etiketiyle ayırt eder.
- Öğrencisinin tahmini YKS puanını ve sıralamasını görür.
- Referans kodunu ya da kodu hazır dolduran kayıt bağlantısını tek dokunuşla kopyalar.
- Koçluğu bitirebilir. Öğrencinin hesabı ve geçmişi kalır.

**Öğrenci**
- O günün görevlerini görür, tamamladığını işaretler.
- Doğru, yanlış ve boş sayılarını girer.
- Son 14 günde kaçırdığı görevleri "Yapılmayanlar" bölümünden tamamlar.
- Yapamadığı görev için koçuna not bırakır.
- Video görevinde kapak resmini, hocayı ve süreyi görür, dokununca YouTube'da izler.
- TYT, AYT ve branş denemelerini kaydeder, net gelişimini grafikte izler.
- Netlerinden son 3 yıla göre tahmini YKS puanını ve sıralamasını görür. Son denemeyi ya da son 3 denemenin ortalamasını seçebilir. Koç bu aracı öğrenci bazında kapatabilir.
- Günlük programını defter sayfası görünümünde resim olarak indirir.
- Onay bekleyen başvurusunu geri çekebilir. Koçluğu bitse de geçmişini görmeye devam eder.

**Yönetici**
- Koç hesabı açar, üyeleri yönetir.
- Öğrenciyi geçmişiyle birlikte başka koça aktarır.
- Koçu olmayan öğrenciyi bir koça bağlar.
- Her koçun onaylı ve bekleyen öğrencilerini ayrı görür.
- Şifresini unutanlar için süreli bağlantı üretir. Kimsenin şifresini göremez.

## Ekranlar

| Net gelişimi | Görüşme takvimi |
|---|---|
| ![Deneme netlerinin grafiği](ekranlar/net-gelisimi.png) | ![Aylık görüşme takvimi](ekranlar/takvim.png) |

| Öğrencinin günü (telefon) | İndirilen program |
|---|---|
| <img src="ekranlar/ogrenci-bugun.png" alt="Öğrencinin günlük görevleri" width="260"> | ![Defter görünümünde günlük program](ekranlar/defter.png) |

Koçun eklediği görev ve öğrencinin girdiği sonuç, karşı tarafta sayfa yenilenmeden görünür.

## Teknik yapı

- **Arka plan:** PHP 8, framework yok
- **Veritabanı:** MySQL / MariaDB
- **Arayüz:** HTML, CSS ve sade JavaScript. Telefon ve tablet için tasarlandı, ana ekrana eklenince uygulama gibi açılır, koyu modu var, dışarıdan kütüphane yüklemez.
- **Video bilgileri:** YouTube Data API v3. Anahtar yalnız sunucuda durur, videolar sitede barındırılmaz.
- **Yayın:** Paylaşımlı hosting, derleme adımı yok
- **Test:** Üyelik, yetki, program, denemeler ve puan hesabı için 900'den fazla otomatik kontrol

## Öne çıkan kararlar

| Sorun | Seçim | Neden |
|---|---|---|
| Site paylaşımlı hosting'de çalışacak | Framework'süz PHP | Sunucuda kurulum ya da derleme gerektirmiyor |
| Kayıt olan herkes bir koçun öğrencisi görünmemeli | Referans kodu ve koç onayı | Kod başkasının eline geçse de son sözü koç söylüyor |
| Koç başka koçun öğrencisini görmemeli | Yetki her istekte sunucuda kontrol ediliyor | Adresteki numarayı değiştirmek erişim sağlamıyor |
| Unutulan şifre güvenle yenilenmeli | Süreli bağlantı, veritabanında yalnızca özeti duruyor | Yönetici kimsenin şifresini öğrenmiyor |
| Silinen görev, girilen sonucu da götürürdü | Sonuç geçmişte saklanıyor | Koç eski çalışmaları izleyebiliyor |
| Gereksiz kişisel veri toplanmamalı | Telefon ve doğum tarihi istenmiyor | İhtiyaç duyulmayan veri tutulmuyor |
| Değişiklikler karşı tarafta hemen görünmeli | Açık sayfa 5 saniyede bir değişiklik soruyor | Paylaşımlı hosting sürekli açık bağlantıya uygun değil |
| ÖSYM puan formülünü tam yayımlamıyor | Katsayılar ÖSYM'nin yayımladığı tablolardan üretiliyor, sonuç "Tahmini" yazıyor | Kesin olmayan sonuç kesinmiş gibi gösterilmiyor |
| Oturum kapanınca formda yazılanlar kayboluyordu | Yazılanlar o sekmede saklanıyor, girişten sonra geri geliyor | Kullanıcı kontrol edip kendisi kaydediyor, şifre alanları hiç saklanmıyor |

## Nasıl geliştirildi?

Ürün fikri, ekran kararları ve canlı denemeler bana ait. Kodu, yönlendirdiğim yapay zekâ ajanları yazdı.

## Sürüm geçmişi

| Sürüm | Yayın tarihi | Neler geldi? |
|---|---|---|
| 10 | 21 Aralık 2026 | Telefon ve tablet: tek satır görev özetleri, önceki görevlerden öneri, yana kayan gün şeridi, ince kaydet çubuğu, ana ekrandan uygulama gibi açılma |
| 9 | 21 Aralık 2026 | Haftanın öğrencinin görüşme gününden başlaması, şeritte görüşme günü işareti, kısalan "Yeni notlar" kutusu |
| 8 | 20 Aralık 2026 | Listelerde YouTube Short'larını gizleme |
| 7 | 20 Aralık 2026 | YouTube oynatma listesinden programa video ekleme, her sekmede bir kez çıkan aydınlatma bildirimi, yenilenen aydınlatma metni |
| 6 | 20 Aralık 2026 | Haftalık durum, "Yeni notlar" bölümü, kod ve kayıt bağlantısı kopyalama, şifreyi göster/gizle, yenilenen aydınlatma metni, Türkçe 404 sayfası |
| 5 | 19 Aralık 2026 | Görev açıklaması ve "yapamadım" notu, "geç tamamlandı" etiketi, koçluk bitince geçmişi görme, başvuruyu geri çekme, öğrenciyi koça bağlama |
| 4 | 18 Aralık 2026 | Yapılmayanlar listesi, koçluğu bitirme, koç için puan ve sıralama, son 3 deneme ortalaması, oturum kapanınca yazılanların korunması |
| 3 | 18 Aralık 2026 | Anlık güncelleme, program kopyalama ve toplu düzenleme, "Takip et" uyarısı, öğrenci aktarma, şifre değiştirme, tahmini YKS puanı ve sıralaması |
| 2 | 18 Aralık 2026 | Yeni arayüz, günlük program ve görevler, denemeler, net grafikleri, hedefler, görüşme takvimi, koyu mod |
| 1 | 18 Aralık 2026 | Üyelik, referans koduyla kayıt, koç onayı, yönetici paneli |

Geliştirme 17 Aralık 2026'da başladı.

## Haklar

© 2026 Abdullah Melih Yılmaz. Tüm hakları saklıdır. Metin ve görseller izinsiz kullanılamaz.
