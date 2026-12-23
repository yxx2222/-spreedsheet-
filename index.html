<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mon Catalogue</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: #0a0a0a; color: #f5f5f5; padding: 20px; max-width: 1000px; margin: 0 auto; }
    header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; border-bottom: 1px solid #222; padding-bottom: 16px; }
    h1 { font-size: 1.5rem; letter-spacing: 0.5px; }
    .controls { display: flex; gap: 12px; margin-bottom: 24px; flex-wrap: wrap; }
    input, select {
      background: #141414; border: 1px solid #2b2b2b; color: #fff;
      padding: 12px 14px; border-radius: 8px; font-size: 0.95rem; flex: 1; min-width: 160px;
    }
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 16px; }
    .card {
      background: #121212; border: 1px solid #242424; border-radius: 10px;
      overflow: hidden; text-decoration: none; color: inherit; display: flex; flex-direction: column;
      transition: transform 0.15s ease, border-color 0.15s ease;
    }
    .card:hover { transform: translateY(-2px); border-color: #444; }
    .card img { width: 100%; height: 180px; object-fit: cover; background: #1e1e1e; }
    .card-body { padding: 12px; display: flex; flex-direction: column; gap: 8px; flex: 1; justify-content: space-between; }
    .title { font-size: 0.9rem; line-height: 1.3; }
    .price-row { display: flex; justify-content: space-between; align-items: center; font-weight: bold; }
    .arrow { color: #5b7cfa; }
  </style>
</head>
<body>
  <header>
    <h1>ARTICLES</h1>
    <span>Catalogue</span>
  </header>

  <div class="controls">
    <input type="text" id="search" placeholder="Rechercher...">
    <select id="sort">
      <option value="recent">Plus récent</option>
      <option value="price-asc">Prix croissant</option>
      <option value="price-desc">Prix décroissant</option>
    </select>
  </div>

  <div class="grid" id="grid"></div>

  <script>
    // Ajoute tes prochains articles ici (copie-colle un bloc entre accolades)
    const items = [
      {
        title: "Nike phenom elite",
        price: 20.00,
        image: "phenom-elite.jpg",
        link: "https://weidian.com/item.html?itemID=7840694096"
      }
    ];

    const grid = document.getElementById("grid");
    const search = document.getElementById("search");
    const sort = document.getElementById("sort");

    function render() {
      const q = search.value.toLowerCase();
      let list = items.filter(item => item.title.toLowerCase().includes(q));

      if (sort.value === "price-asc") list.sort((a, b) => a.price - b.price);
      else if (sort.value === "price-desc") list.sort((a, b) => b.price - a.price);

      grid.innerHTML = list.map(item => `
        <a class="card" href="${item.link}" target="_blank" rel="noopener">
          <img src="${item.image}" alt="${item.title}">
          <div class="card-body">
            <div class="title">${item.title}</div>
            <div class="price-row">
              <span>${item.price.toFixed(2)} €</span>
              <span class="arrow">→</span>
            </div>
          </div>
        </a>
      `).join("");
    }

    search.addEventListener("input", render);
    sort.addEventListener("change", render);
    render();
  </script>
</body>
</html>
