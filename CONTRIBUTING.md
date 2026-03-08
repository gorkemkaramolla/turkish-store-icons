# Contributing / Katkıda Bulunma

Thanks for helping grow this collection!
Bu koleksiyonu büyütmeye yardımcı olduğunuz için teşekkürler!

---

## How to Add a New Brand Icon / Yeni Marka İkonu Nasıl Eklenir

1. **Prepare the image / Görseli hazırlayın**
   - Format: PNG preferred (JPG/WEBP accepted) / Format: PNG tercih edilir (JPG/WEBP kabul edilir)
   - Filename: lowercase, words separated by hyphens — e.g. `brand-name.png` / Dosya adı: küçük harf, kelimeler tire ile ayrılmış — örn. `marka-adi.png`
   - Minimum size: 200×200px / Minimum boyut: 200×200px
   - Transparent background recommended for PNG / PNG için şeffaf arka plan önerilir

2. **Add the file / Dosyayı ekleyin**
   - Place it in the `icons/` folder / `icons/` klasörüne koyun

3. **Update the dataset / Veri setini güncelleyin**
   - Open `dataset/brands.json` / `dataset/brands.json` dosyasını açın
   - Add a new entry, keep the array sorted alphabetically by `slug` / `slug` alanına göre alfabetik sırada yeni bir kayıt ekleyin:

   ```json
   {
     "name": "Marka Adı",
     "slug": "marka-adi",
     "file": "marka-adi.png",
     "category": "fashion"
   }
   ```

   Available categories / Mevcut kategoriler:
   `supermarket` · `fashion` · `food-drink` · `electronics` · `jewelry` · `sports` · `kids` · `beauty` · `optician` · `home` · `bank-atm` · `other`

4. **Open a Pull Request / Pull Request açın**
   - Title / Başlık: `Add [Brand Name] icon`
   - That's it! / Hepsi bu kadar!

---

## Naming Conventions / İsimlendirme Kuralları

| ✅ Good / Doğru | ❌ Bad / Yanlış |
|---------|--------|
| `migros.png` | `Migros.PNG` |
| `shake-shack.png` | `shakeshack.png` |
| `adidas-kids.png` | `adidas kids.png` |
