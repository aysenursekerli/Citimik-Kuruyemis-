# Teknik Spesifikasyon: "Çıtımık" Modern Web Vitrini

## 1. Proje Özeti & Marka Kimliği
- [cite_start]**Marka Adı:** Çıtımık 
- **Konsept:** Modern kuruyemiş dükkanı için "Social-Hub" tarzı minimalist vitrin.
- **Renk Paleti:** - Arka Plan: #FDFBF7 (Kırık Beyaz/Krem)
    - Birincil (Vurgu): #8DA399 (Soft Adaçayı Yeşili)
    - İkincil (Metin/Detay): #5D4037 (Sütlü Kahve / Toprak Tonu)
- **Mod:** Aydınlık (Light Mode) ancak göz yormayan soft geçişli.

## 2. Teknik Yığın (Tech Stack)
- **Framework:** Next.js (App Router) veya React.
- **Styling:** Tailwind CSS.
- **Animasyonlar:** Framer Motion (Yumuşak fade-in ve hover efektleri için).
- **İkon Seti:** Lucide-React veya Phosphor Icons (Minimalist hatlara sahip olanlar).

## 3. Sayfa Yapısı & Fonksiyonel Gereksinimler
### A. Header (Sticky)
- [cite_start]Sol tarafta "Çıtımık"  logotip (SVG veya Image placeholder).
- Sağ tarafta sadece 3 buton: "Neredeyiz?", "Yaz Bize", "Instagram".

### B. Hero Section (Giriş)
- Ekranın %80'ini kaplayan, büyük fontlu bir karşılama metni.
- Arka planda hafifçe hareket eden (floating) soyut pastel şekiller.
- Ortalanmış, yüksek kaliteli bir ürün fotoğrafı alanı (placeholder).

### C. Dinamik Galeri (Masonry Grid)
- 6-8 adet farklı boyutlarda görsel kartı.
- Kartların köşeleri `rounded-3xl` (çok yuvarlak) olmalı.
- Üzerine gelince (hover) hafifçe yukarı kayma (bounce) efekti.

### D. İletişim & Sosyal Medya (Action Cards)
- **WhatsApp Butonu:** Yeşil tonlarında değil, marka renklerine (Soft Yeşil) uygun tasarlanmış büyük bir kart. Tıklandığında direkt `wa.me` linkine gitmeli.
- **Instagram Butonu:** Estetik bir logo ve "Bizi Takip Et" yazısı.
- **Harita:** Google Maps iframe, özel bir grayscale (gri tonlamalı) filtre ile sitenin soft havasına uydurulmalı.

## 4. Kullanıcı Deneyimi (UX) Kuralları
- **Sipariş Sistemi:** Kesinlikle hiçbir "Sepete Ekle" veya "Ödeme" fonksiyonu bulunmayacak.
- **Responsive:** Mobil görünümde tek sütunlu, kartların geniş olduğu bir yapı.
- **Tipografi:** Başlıklar `font-serif` (Playfair Display), gövde metinleri `font-sans`.

## 5. SEO & Performans
- Görseller için `next/image` optimizasyonu.
- [cite_start]Yerel SEO için meta açıklamaları (Örn: "Tazeliğin en çıtır hali Çıtımık Kuruyemiş" ).