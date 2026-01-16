// Array mit allen Produkten
const products = [
  {name: "Home Design Vase – Elegant", price: 39.00, category: "home", newItem: true},
  {name: "Auto Handyhalter", price: 19.00, category: "auto", newItem: false},
  {name: "3D Puzzle Spielzeug", price: 15.00, category: "toys", newItem: true},
  // weitere Produkte hier eintragen
];

// Funktion um Produkte automatisch in den Shop einzufügen
function loadProducts() {
  const container = document.querySelector('.products');
  container.innerHTML = ''; // leeren

  products.forEach(product => {
    const div = document.createElement('div');
    div.className = 'product';
    div.dataset.category = product.category;

    // NEU-Badge
    const badge = product.newItem ? '<div class="badge-new">NEU</div>' : '';

    div.innerHTML = `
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

// Produkte beim Laden der Seite automatisch einfügen
document.addEventListener('DOMContentLoaded', loadProducts);
