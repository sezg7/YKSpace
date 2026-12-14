# YKSpace — YKS (TYT & AYT) Odak & Ders Çalışma Portalı

**Canlı Demo:** [https://sezg7.github.io/YKSpace/](https://sezg7.github.io/YKSpace/)

YKSpace, YKS hazırlık sürecindeki öğrencilerin önerilen videolar, yorumlar ve Shorts gibi dikkat dağıtıcı unsurlara maruz kalmadan ders izleyebilmesi, deneme sürelerini takip edebilmesi ve günlük çalışma düzenini tek bir ekrandan yönetebilmesi için tasarlanmış, karanlık mod destekli tek dosyalık bir web uygulamasıdır.

## Özellikler

- **Hazır YKS Oynatma Listeleri & Özel Listeler:** Fizik, Biyoloji, Kimya, Matematik, Geometri ve Özel Listelerim kategorileri; tek tıkla oynatma listesi veya tekil video ekleme, düzenleme ve silme.
- **Dikkat Dağıtmayan Odak Oynatıcı:** Resmi `youtube-nocookie.com` gömme altyapısı, **Mod: No-Cookie / Standart / Alternatif** geçişi, **Önceki / Sonraki** ve **Bölüm No** seçici ile **Sinema Modu**.
- **Kronometre & Sınav Zamanlayıcısı:** Üst barda varsayılan olarak açılan net çalışma kronometresi ve tek tıkla geçilebilen **Pomodoro (25 dk)**, **Derin Odak (50 dk)**, **TYT Deneme (165 dk)**, **AYT Deneme (180 dk)** ve **Özel Süre** geri sayımı.
- **Günlük Çalışma Panosu:** Öncelik ve ders etiketli **Yapılacaklar (To-Do)** listesi, tamamlanan görevlerin saat damgasıyla aktarıldığı **Yaptıklarım** panosu ve tek tıkla `.txt` özet dışa aktarma.
- **Videoya Özel & Ders Bazlı Not Defteri:** İzlenen aktif video/bölüme özel kaydedilen notlar (videoya geri dönünce otomatik yüklenir), zaman damgalı ders notları ve `.txt` / `.md` indirme.
- **Kişiselleştirme & Motivasyon:** Üst barda her an görünür düzenlenebilir **YKS Hedefim** rozeti, sürekli yenilenen motivasyon sözleri ve 4 farklı göz yormayan karanlık tema (**Derin Uzay, Gece İndigo, Zümrüt Odak, Sıcak Kömür**).
- **Tamamen Yerel Kalıcılık:** Backend gerektirmez; tüm notlar, listeler, görevler ve çalışma süreleri tarayıcının `localStorage` hafızasında saklanır.
- **Web, Tablet & Mobil Uyumlu:** Masaüstünde 3 sütunlu kokpit, tablette yan yana çalışma düzeni ve mobilde açılır liste çekmecesi ile tüm cihazlarda akıcı çalışır.

## Kendi Hesabında Yayınlama (GitHub Pages)

1. Bu repodaki `index.html` dosyasını kendi reponuza yükleyin veya repoyu **Fork** edin.
2. GitHub reponuzda **Settings > Pages** sekmesine gidin.
3. **Build and deployment > Source** kısmından **Deploy from a branch** seçin.
4. **Branch** olarak `main` ve `/(root)` seçip **Save** butonuna tıklayın.

## Yerel Bilgisayarda Çalıştırma

YouTube gömülü oynatıcısının `Referer` politikası nedeniyle `index.html` dosyasını doğrudan `file://` olarak açmak yerine basit bir yerel sunucu ile açmanız önerilir:

```bash
python3 -m http.server 8000
```

Ardından tarayıcıdan `http://localhost:8000` adresine gidin.

## Not

Bazı YouTube kanalları belirli videolarda *"Başka web sitelerinde oynatmaya izin ver"* ayarını kapatmış olabilir. Bu durumlarda oynatıcı başlığındaki **YouTube** butonu ile dersi doğrudan yeni sekmede açabilirsiniz.

## Lisans

Bu proje kişisel ve eğitim amaçlı ücretsiz kullanım için paylaşılmıştır.