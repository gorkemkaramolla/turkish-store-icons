# Contributing

Thanks for helping grow this collection!

## How to Add a New Brand Icon

1. **Prepare the image**
   - Format: PNG preferred (JPG/WEBP accepted)
   - Filename: lowercase, words separated by hyphens — e.g. `brand-name.png`
   - Minimum size: 200×200px
   - Transparent background recommended for PNG

2. **Add the file**
   - Place it in the `icons/` folder

3. **Update the dataset**
   - Open `dataset/brands.json`
   - Add a new entry (keep the array sorted alphabetically by `slug`):

   ```json
   {
     "name": "Brand Name",
     "slug": "brand-name",
     "file": "brand-name.png",
     "category": "fashion"
   }
   ```

   Available categories: `supermarket`, `fashion`, `food-drink`, `electronics`, `jewelry`, `sports`, `kids`, `beauty`, `optician`, `home`, `bank-atm`, `other`

4. **Open a Pull Request**
   - Title: `Add [Brand Name] icon`
   - That's it!

## Naming Conventions

| ✅ Good | ❌ Bad |
|---------|--------|
| `migros.png` | `Migros.PNG` |
| `shake-shack.png` | `shakeshack.png` |
| `adidas-kids.png` | `adidas kids.png` |
