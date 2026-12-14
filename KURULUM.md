# Sudoku – Telefona Kurulum

Oyun toplam yaklaşık 45 KB. İnternet sadece ilk kurulumda bir kez gerekir.

## Yol 1 – Uygulama gibi (önerilen)

Ana ekranda ikonu olur, tam ekran açılır, internetsiz çalışır.

**Bilgisayarda (bir kere, ~5 dakika):**

1. https://github.com adresinde ücretsiz bir hesap aç.
2. Sağ üstteki **+** → **New repository**.
   - Repository name: `sudoku`
   - **Public** seçili olsun → **Create repository**.
3. Açılan sayfada **uploading an existing file** bağlantısına tıkla.
4. Bu klasördeki şu 5 dosyayı sürükleyip bırak:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`
   → **Commit changes**.
5. **Settings** → soldan **Pages** →
   - Source: **Deploy from a branch**
   - Branch: **main**, klasör **/ (root)** → **Save**.
6. 1–2 dakika bekle. Sayfanın üstünde adresin çıkar:
   `https://KULLANICI-ADIN.github.io/sudoku/`

**Telefonda (Samsung Galaxy A34):**

1. **Chrome**'da yukarıdaki adresi aç.
2. Sağ üstteki **⋮** menü → **Ana ekrana ekle** (veya **Uygulamayı yükle**) → **Yükle**.
3. Ana ekranda **Sudoku** ikonu çıkar. Artık internet olmadan açılır.
   Denemek için uçak modunu açıp ikona dokun.

## Yol 2 – Hesapsız, tek dosya

1. `index.html` dosyasını telefona at (USB kablo, Google Drive, kendine WhatsApp vb.).
2. Telefonda **Dosyalarım** → dosyaya dokun → **Samsung Internet** ile aç.

Bu yolda ana ekran ikonu ve tam ekran olmaz. Bazı tarayıcılarda otomatik kayıt da çalışmayabilir.

## Oyunu güncellersen (Yol 1)

GitHub'a yeni `index.html` dosyasını yükle ve `sw.js` içindeki `sudoku-v1` yazısını `sudoku-v2` yap.
Telefon interneteyken uygulamayı iki kere açıp kapatınca yeni sürüm gelir.
