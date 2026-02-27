# MEDICINE-PH-OTC
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Medicine PH</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header>
    <img src="logo.png" alt="Medicine PH Logo" class="logo" />
    <h1>Medicine PH</h1>
    <p>Your trusted OTC guide</p>
  </header>

  <main>
    <input type="text" placeholder="Search medicine..." class="search-bar" />

    <section class="categories">
      <h2>Categories</h2>
      <ul>
        <li>Pain Relief</li>
        <li>Cough & Cold</li>
        <li>Vitamins</li>
        <li>Digestive Health</li>
      </ul>
    </section>

    <section class="popular-links">
      <h2>Popular OTC Medicines</h2>
      <ul>
        <li><a href="paracetamol.html">Paracetamol</a></li>
        <li><a href="loperamide.html">Loperamide</a></li>
        <li><a href="cetirizine.html">Cetirizine</a></li>
      </ul>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Medicine PH. For informational purposes only.</p>
  </footer>
</body>
</html>
/* styles.css */
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background: #f9f9f9;
  color: #333;
}

header {
  text-align: center;
  padding: 20px;
  background: #e0f7f1;
}

.logo {
  width: 80px;
  margin-bottom: 10px;
}

.search-bar {
  display: block;
  margin: 20px auto;
  padding: 10px;
  width: 80%;
  max-width: 400px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.categories, .popular-links {
  padding: 20px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  margin: 10px 0;
}

a {
  color: #00796b;
  text-decoration: none;
}

footer {
  text-align: center;
  padding: 10px;
  background: #e0f7f1;
  font-size: 0.9em;
}
