## Ordnerstruktur
```
3dcreateworks8/
│
├─ index.html
├─ shop.html
├─ css/
│   └─ style.css
├─ js/
│   └─ products.js
└─ assets/
    └─ images/
        └─ placeholder.png
```

---

## index.html (Startseite)
```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>3dcreateworks8 – 3D gedruckte Designs</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>3dcreateworks8</h1>
  <nav>
    <a href="index.html">Start</a>
    <a href="shop.html">Shop</a>
  </nav>
</header>
<section class="hero">
  <h2>3D gedruckte Produkte für dein Zuhause</h2>
  <p>Deko, Haushalt, Home Design & mehr</p>
  <a class="button" href="shop.html">Jetzt entdecken</a>
</section>
<footer>
  <p>© 2026 3dcreateworks8</p>
</footer>
</body>
</html>
```

---

## shop.html (Shop-Seite mit Kategorie-Filter)
```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Shop – 3dcreateworks8</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
  <h1>3dcreateworks8</h1>
  <nav>
    <a href="index.html">Start</a>
    <a href="shop.html">Shop</a>
  </nav>
</header>
<h2 class="center">Shop</h2>
<div class="categories">
  <button onclick="filterCategory('all')">Alle</button>
  <button onclick="filterCategory('house')">Haushalt · Bad · Küche</button>
  <button onclick="filterCategory('home')">Wohnen · Home Design</button>
  <button onclick="filterCategory('auto')">Auto Gadgets & Teile</button>
  <button onclick="filterCategory('toys')">Spielzeuge</button>
</div>
<div class="products">
  <!-- Produkte werden automatisch aus products.js geladen -->
</div>
<script src="js/products.js"></script>
<footer>
  <p>© 2026 3dcreateworks8</p>
</footer>
</body>
</html>
```

---

## css/style.css
```css
body { margin:0; font-family:"Segoe UI", sans-serif; background:#f7f6f4; color:#2b2b2b; }
header { background:white; padding:20px 40px; display:flex; justify-content:space-between; align-items:center; border-bottom:1px solid #ddd; }
header h1 { font-weight:300; letter-spacing:2px; }
nav a { margin-left:25px; text-decoration:none; color:#333; font-weight:500; }
.hero { padding:80px 20px; text-align:center; background:#eae7e2; }
.hero h2 { font-size:36px; font-weight:300; }
.hero p { font-size:18px; color:#555; }
.button { display:inline-block; margin-top:25px; padding:14px 35px; background:#2b2b2b; color:white; text-decoration:none; border-radius:30px; }
.center { text-align:center; margin-top:40px; }
.categories { text-align:center; margin:40px 0; }
.categories button { background:transparent; border:1px solid #aaa; padding:10px 18px; margin:5px; border-radius:25px; cursor:pointer; }
.categories button:hover { background:#2b2b2b; color:white; }
.products { display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:30px; padding:0 40px 60px; }
.product { position:relative; background:white; border-radius:12px; padding:15px; text-align:center; box-shadow:0 8px 25px rgba(0,0,0,0.06); }
.product img { width:100%; border-radius:10px; }
.product h3 { font-weight:400; margin:15px 0 5px; }
.price { font-size:18px; font-weight:bold; }
.shipping { font-size:13px; color:#777; margin-bottom:10px; }
.badge-new { position:absolute; top:12px; left:12px; background:#2b2b2b; color:white; padding:6px 12px; font-size:12px; letter-spacing:1px; border-radius:20px; }
footer { text-align:center; padding:30px; background:white; border-top:1px solid #ddd; }
```

---

## js/products.js (Produktliste & Kategorie-Filter)
```js
const products = [
  {name:"Home Design Vase – Elegant", price:39.00, category:"home", newItem:true},
  {name:"Auto Handyhalter", price:19.00, category:"auto", newItem:false},
  {name:"3D Puzzle Spielzeug", price:15.00, category:"toys", newItem:true},
  // weitere Produkte hier eintragen
];

function loadProducts(){
  const container=document.querySelector('.products');
  container.innerHTML='';
  products.forEach(product=>{
    const div=document.createElement('div');
    div.className='product';
    div.dataset.category=product.category;
    const badge=product.newItem?'<div class="badge-new">NEU</div>':'';
    div.innerHTML=`
      ${badge}
      <img src="assets/images/placeholder.png">
      <h3>${product.name}</h3>
      <p class="price">${product.price.toFixed(2)} €</p>
      <p class="shipping">zzgl. 2,49 € Versand</p>
      <form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_blank">
        <input type="hidden" name="cmd" value="_xclick">
        <input type="hidden" name="business" value="taner.goerkem@outlook.de">
        <input type="hidden" name="item_name" value="${product.name}">
        <input type="hidden" name="amount" value="${product.price.toFixed(2)}">
        <input type="hidden" name="currency_code" value="EUR">
        <input type="submit" class="button" value="Jetzt kaufen">
      </form>
    `;
    container.appendChild(div);
  });
}
document.addEventListener('DOMContentLoaded', loadProducts);

function filterCategory(category){
  const products=document.querySelectorAll('.product');
  products.forEach(product=>{
    if(category==='all'||product.dataset.category===category){
      product.style.display='block';
    } else {
      product.style.display='none';
    }
  });
}
```

---

## assets/images/placeholder.png
- Einfach ein beliebiges Platzhalterbild einfügen. Später durch echte Produktbilder ersetzen.

---

### Nächste Schritte: Online gehen

1. **Domain & Hosting**
   - Domain z.B. `www.3dcreateworks8.de` kaufen
   - Hosting bei Strato, Ionos, All-Inkl, etc. auswählen

2. **Hochladen**
   - Per FTP oder Hosting-Dateimanager: den kompletten Ordner `3dcreateworks8` hochladen

3. **Testen**
   - Browser: `www.3dcreateworks8.de/index.html` → Startseite
   - Klick auf „Shop“ → `shop.html`
   - Produkte, Filter, Buttons prüfen

4. **PayPal Live-Check**
   - Funktioniert direkt, Zahlungen gehen an `taner.goerkem@outlook.de`

5. **SSL & HTTPS**
   - Meist vom Hosting automatisch (Let’s Encrypt) → wichtig für Vertrauen

6. **Bilder & Produkte einpflegen**
   - Platzhalterbilder ersetzen
   - JS-Array für 50+ Produkte erweitern

