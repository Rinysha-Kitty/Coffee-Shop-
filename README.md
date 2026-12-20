# Coffee-Shop-
https://onecompiler.com/html/45cdan7yk
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Purr & Pour — Kitty Coffee Shop</title>
  <style>
    :root {
      --bg-color: #fff5f8;
      --card-bg: #ffffff;
      --text-color: #5c434a;
      --accent-color: #ff9ebb;
      --accent-hover: #ff7ea6;
      --border-color: #ffd6e3;
      --price-color: #d95b82;
      --shadow: 0 8px 20px rgba(255, 158, 187, 0.25);
    }

    /* Night Mode Colors */
    body.night-mode {
      --bg-color: #1c1829;
      --card-bg: #2a243d;
      --text-color: #f3e8ff;
      --accent-color: #a78bfa;
      --accent-hover: #8b5cf6;
      --border-color: #413761;
      --price-color: #fbcfe8;
      --shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      transition: background-color 0.3s ease, color 0.3s ease, border-color 0.3s ease;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      padding: 20px;
      display: flex;
      justify-content: center;
    }

    .container {
      max-width: 700px;
      width: 100%;
    }

    /* Header & Night Filter Toggle */
    header {
      text-align: center;
      background-color: var(--card-bg);
      padding: 25px;
      border-radius: 24px;
      border: 3px solid var(--border-color);
      box-shadow: var(--shadow);
      margin-bottom: 25px;
      position: relative;
    }

    .cat-ears {
      font-size: 2.5rem;
      margin-bottom: 5px;
    }

    h1 {
      font-size: 2rem;
      margin-bottom: 8px;
    }

    .subtitle {
      font-size: 0.95rem;
      opacity: 0.85;
      margin-bottom: 18px;
    }

    .night-btn {
      background-color: var(--accent-color);
      color: #fff;
      border: none;
      padding: 10px 20px;
      font-size: 0.95rem;
      font-weight: bold;
      border-radius: 50px;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    }

    .night-btn:hover {
      background-color: var(--accent-hover);
      transform: scale(1.05);
    }

    /* Menu Sections */
    .menu-section {
      background-color: var(--card-bg);
      padding: 22px;
      border-radius: 24px;
      border: 3px solid var(--border-color);
      box-shadow: var(--shadow);
      margin-bottom: 20px;
    }

    .menu-section h2 {
      font-size: 1.4rem;
      border-bottom: 2px dashed var(--border-color);
      padding-bottom: 10px;
      margin-bottom: 15px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .menu-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 0;
      border-bottom: 1px solid var(--border-color);
    }

    .menu-item:last-child {
      border-bottom: none;
    }

    .item-info h3 {
      font-size: 1.1rem;
      margin-bottom: 4px;
    }

    .item-info p {
      font-size: 0.85rem;
      opacity: 0.8;
    }

    .price {
      font-weight: bold;
      font-size: 1.1rem;
      color: var(--price-color);
      background-color: var(--bg-color);
      padding: 6px 12px;
      border-radius: 14px;
      border: 1px solid var(--border-color);
    }

    footer {
      text-align: center;
      font-size: 0.85rem;
      opacity: 0.75;
      margin-top: 10px;
    }
  </style>
</head>
<body>

  <div class="container">
    <header>
      <div class="cat-ears">🐱☕🐾</div>
      <h1>Purr & Pour Café</h1>
      <p class="subtitle">Cozy drinks, sweet treats, and sleepy kitties</p>
      <button class="night-btn" id="themeToggle" onclick="toggleNightMode()">
        🌙 Night Filter: OFF
      </button>
    </header>

    <!-- Drinks Menu -->
    <section class="menu-section">
      <h2>☕ Kitty Drinks</h2>
      
      <div class="menu-item">
        <div class="item-info">
          <h3>Calico Caramel Latte</h3>
          <p>Espresso, steamed milk, caramel drizzle & a mini paw marshmallow</p>
        </div>
        <span class="price">$4.75</span>
      </div>

      <div class="menu-item">
        <div class="item-info">
          <h3>Matcha Meowcha</h3>
          <p>Creamy ceremonial green tea latte with vanilla cold foam</p>
        </div>
        <span class="price">$5.00</span>
      </div>

      <div class="menu-item">
        <div class="item-info">
          <h3>Strawberry Whisker Milk</h3>
          <p>Sweet chilled strawberry milk topped with whipped cream</p>
        </div>
        <span class="price">$4.25</span>
      </div>

      <div class="menu-item">
        <div class="item-info">
          <h3>Sleepy Chamomile Tea</h3>
          <p>Warm honey chamomile tea served in a cat-ear mug</p>
        </div>
        <span class="price">$3.50</span>
      </div>
    </section>

    <!-- Treats Menu -->
    <section class="menu-section">
      <h2>🧁 Sweet Treats</h2>
      
      <div class="menu-item">
        <div class="item-info">
          <h3>Paw-Print Sugar Cookie</h3>
          <p>Soft vanilla butter cookie with pink strawberry icing</p>
        </div>
        <span class="price">$2.75</span>
      </div>

      <div class="menu-item">
        <div class="item-info">
          <h3>Taiyaki Fish Pastry</h3>
          <p>Warm fish-shaped waffle filled with Nutella or sweet red bean</p>
        </div>
        <span class="price">$4.50</span>
      </div>

      <div class="menu-item">
        <div class="item-info">
          <h3>Tuxedo Cat Brownie</h3>
          <p>Fudgy dark chocolate brownie with white chocolate drizzle</p>
        </div>
        <span class="price">$3.75</span>
      </div>
    </section>

    <footer>
      <p>🐾 Come pet the kitties while you sip! Open 8 AM – 9 PM 🐾</p>
    </footer>
  </div>

  <script>
    function toggleNightMode() {
      const body = document.body;
      const btn = document.getElementById('themeToggle');
      
      body.classList.toggle('night-mode');
      
      if (body.classList.contains('night-mode')) {
        btn.textContent = '☀️ Day Mode: ON';
      } else {
        btn.textContent = '🌙 Night Filter: OFF';
      }
    }
  </script>

</body>
</html>
