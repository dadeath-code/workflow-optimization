<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Pricing Cards</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f4f4f4;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.container {
  display: flex;
  gap: 20px;
}

.pricing {
  width: 260px;
  background: #fff;
  box-shadow: 0 0 10px #ccc;
  padding: 20px;
  border-radius: 10px;
  text-align: center;
}

.title {
  font-size: 22px;
  font-weight: bold;
}

.price {
  font-size: 20px;
  color: green;
  margin: 10px 0;
}

.features {
  list-style: none;
  padding: 0;
  margin: 15px 0;
}

.features li {
  padding: 6px;
  border-bottom: 1px solid #eee;
}

.btn {
  background: blue;
  color: white;
  padding: 10px;
  border: none;
  margin-top: 10px;
  width: 100%;
  border-radius: 5px;
  cursor: pointer;
}

.btn:hover {
  background: darkblue;
}
</style>
</head>

<body>

<div class="container" id="app"></div>

<script>
function Card(title, price, features) {
  return `
    <div class="pricing">
      <h2 class="title">${title}</h2>
      <p class="price">${price}</p>
      <ul class="features">
        ${features.map(f => `<li>${f}</li>`).join("")}
      </ul>
      <button class="btn">Start Trial</button>
    </div>
  `;
}

// Render multiple cards
const app = document.getElementById("app");

app.innerHTML = `
  ${Card("Basic Plan", "$9.99/month", [
    "1 GB Storage",
    "Basic Support",
    "All Core Features"
  ])}

  ${Card("Pro Plan", "$19.99/month", [
    "10 GB Storage",
    "Priority Support",
    "Advanced Features"
  ])}
`;
</script>

</body>
</html>



fix all syntax and layout issues in this HTML/CSS snippet.
Correct typos, improve spacing and alignment, and ensure proper HTML structure.

Then refactor the code into a reusable component using JavaScript,
so I can dynamically create multiple pricing cards with different data.
