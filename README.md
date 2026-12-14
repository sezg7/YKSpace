# YKSpace — YKS (TYT & AYT) Odak & Ders Çalışma Portalı

YKSpace, YKS hazırlık sürecindeki öğrencilerin önerilen videolar, yorumlar ve Shorts gibi dikkat dağıtıcı unsurlara maruz kalmadan ders izleyebilmesi, deneme sürelerini takip edebilmesi ve günlük çalışma düzenini tek bir ekrandan yönetebilmesi için tasarlanmış, karanlık mod destekli tek dosyalık bir web uygulamasıdır.

## Özellikler

- **Hazır YKS Oynatma Listeleri & Özel Listeler:** Fizik, Biyoloji, Kimya, Matematik, Geometri ve Özel Listelerim kategorileri; tek tıkla oynatma listesi veya tekil video ekleme, düzenleme ve silme.
- **Dikkat Dağıtmayan Odak Oynatıcı:** Resmi `youtube-nocookie.com` gömme altyapısı, **Mod: No-Cookie / Standart / Alternatif** geçişi, **Önceki / Sonraki** ve **Bölüm No** seçici ile **Sinema Modu**.
- **Kronometre & Sınav Zamanlayıcısı:** Üst barda varsayılan olarak açılan net çalışma kronometresi ve tek tıkla geçilebilen **Pomodoro (25 dk)**, **Derin Odak (50 dk)**, **TYT Deneme (165 dk)**, **AYT Deneme (180 dk)** ve **Özel Süre** geri sayımı.
- **Günlük Çalışma Panosu:** Öncelik ve ders etiketli **Yapılacaklar (To-Do)** listesi, tamamlanan görevlerin saat damgasıyla aktarıldığı **Yaptıklarım** panosu ve tek tıkla `.txt` özet dışa aktarma.
- **Videoya Özel & Ders Bazlı Not Defteri:** İzlenen aktif video/bölüme özel kaydedilen notlar (videoya geri dönünce otomatik yüklenir), zaman damgalı ders notları ve `.txt` / `.md` indirme.
- **Kişiselleştirme & Motivasyon:** Üst barda her an görünür düzenlenebilir **YKS Hedefim** rozeti, sürekli yenilenen motivasyon sözleri ve 4 farklı göz yormayan karanlık tema (**Derin Uzay, Gece İndigo, Zümrüt Odak, Sıcak Kömür**).
- **Tamamen Yerel Kalıcılık:** Backend gerektirmez; tüm notlar, listeler, görevler ve çalışma süreleri tarayıcının `localStorage` hafızasında saklanır.

## Kurulum & GitHub Pages ile Yayınlama

1. Bu repodaki `index.html` dosyasını kullanın (veya kendi reponuza yükleyin).
2. GitHub reponuzda **Settings > Pages** sekmesine gidin.
3. **Build and deployment > Source** kısmından **Deploy from a branch** seçin.
4. **Branch** olarak `main` ve `/(root)` seçip **Save** butonuna tıklayın.
5. 1–2 dakika içinde `https://<kullanici-adiniz>.github.io/<repo-adiniz>/` adresinden web, tablet ve mobilde kullanabilirsiniz.

## Yerel Bilgisayarda Çalıştırma

YouTube gömülü oynatıcısının `Referer` politikası nedeniyle dosyayı doğrudan `file://` olarak açmak yerine basit bir yerel sunucu ile açmanız önerilir:

```bash
python3 -m http.server 8000