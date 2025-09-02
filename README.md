# 1Sept_Stock
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Stock Details</title>
  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: #f5f7fa;
      color: #2c3e50;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    header {
      background: linear-gradient(90deg, #0f2027, #203a43, #2c5364);
      color: #ffffff;
      padding: 1.5rem;
      text-align: center;
      font-size: 2rem;
      font-weight: 600;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
      letter-spacing: 0.8px;
    }

    .container {
      display: flex;
      flex: 1;
    }

    .sidebar {
      background-color: #1e272e;
      color: #ffffff;
      width: 250px;
      padding: 1.2rem;
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }

    .sidebar button {
      background: transparent;
      border: none;
      color: #dcdde1;
      padding: 0.8rem 1rem;
      width: 100%;
      text-align: left;
      font-size: 1rem;
      cursor: pointer;
      border-left: 4px solid transparent;
      border-radius: 4px;
      transition: all 0.3s ease;
    }

    .sidebar button:hover,
    .sidebar button.active {
      background: #0abde3;
      color: #ffffff;
      border-left: 4px solid #00cec9;
      font-weight: bold;
    }

    .content {
      flex: 1;
      padding: 2rem;
      background: #f5f7fa;
      overflow-y: auto;
    }

    .section-title {
      font-size: 1.5rem;
      margin: 1.5rem 0 0.5rem;
      color: #34495e;
      border-bottom: 2px solid #dcdde1;
      padding-bottom: 0.4rem;
    }

    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1rem;
      margin-top: 1rem;
    }

    .card {
      background: #ffffff;
      border-left: 6px solid #2ecc71;
      border-radius: 10px;
      padding: 1rem;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.06);
      transition: transform 0.2s ease;
    }

    .card:hover {
      transform: translateY(-4px);
    }

    .card h4 {
      margin: 0;
      font-size: 1.05rem;
      font-weight: 600;
      color: #2c3e50;
    }

    .card p {
      margin: 0.4rem 0 0;
      font-size: 1.2rem;
      color: #2f3542;
      font-weight: bold;
    }

    @media (max-width: 768px) {
      .container {
        flex-direction: column;
      }

      .sidebar {
        flex-direction: row;
        overflow-x: auto;
        width: 100%;
        padding: 0.8rem;
      }

      .sidebar button {
        flex: 1;
        text-align: center;
        border-left: none;
        border-bottom: 4px solid transparent;
      }

      .sidebar button:hover,
      .sidebar button.active {
        border-bottom: 4px solid #00cec9;
        border-left: none;
      }
    }
  </style>
</head>
<body>
  <header>Stock Details (1 Sept 2025)</header>
  <div class="container">
    <div class="sidebar">
      <button onclick="showStock('savda')" id="btn-savda" class="active">1. Savda</button>
      <button onclick="showStock('jamner')" id="btn-jamner">2. Jamner</button>
      <button onclick="showStock('shirpur')" id="btn-shirpur">3. Shirpur Chopada</button>
      <button onclick="showStock('tembhurni')" id="btn-tembhurni">4. Tembhurni</button>
    </div>
    <div class="content" id="stockContent"></div>
  </div>

  <script>
    const createCards = (items) => {
      return items.map(item => `
        <div class="card">
          <h4>${item.name}</h4>
          <p>${item.qty}</p>
        </div>
      `).join('');
    };

    const stockData = {
      savda: {
        inward: [
          { name: "Truti", qty: "50 KG" },
          { name: "Germination Paper", qty: "25 KG" }
        ],
        outward: [],
        balance: [
          { name: "King Brown Box (Nos)", qty: "2300" },
          { name: "Bandhan Premium", qty: "1500" },
          { name: "Alaa White Box (Nos)", qty: "500" },
          { name: "Roshana Box (Nos)", qty: "0" },
          { name: "Laibaah Box (Nos)", qty: "350" },
          { name: "Haniya Box (Nos)", qty: "800" },
          { name: "Shabad Box(Nos)", qty: "280" },
          { name: "Vaccum Bag 13kg", qty: "1720 KG" },
          { name: "PE Form 1.5 MM (Nos)", qty: "7500" },
          { name: "Sachets (Nos)", qty: "0" },
          { name: "Fevicol", qty: "258 KG" },
          { name: "Germination Paper", qty: "288 KG" },
          { name: "Fungicide", qty: "4 KG" },
          { name: "Truti", qty: "445 KG" },
          { name: "Bleaching Powder", qty: "8.9 KG" },
          { name: "Rubber", qty: "0" },
          { name: "King Sticker (Nos)", qty: "56000" },
          { name: "Alaa Sticker (Nos)", qty: "4650000" },
          { name: "Roshana Sticker (Nos)", qty: "2610000" },
          { name: "Other Sticker", qty: "2520000" }
        ]
      },
      jamner: {
        inward: [
          { name: "Truti", qty: "50 KG" },
          { name: "Germination Paper", qty: "25 KG" }
        ],
        outward: [
          { name: "Roshana Box (Nos)", qty: "2138 nos" },
          { name: "Vaccum Bag 13kg", qty: "67.73 KG" },
          { name: "PE Form 1.5 MM (Nos)", qty: "10430 nos" },
          { name: "Sachets (Nos)", qty: "1490 nos" },
          { name: "Fevicol", qty: "8 KG" },
          { name: "Germination Paper", qty: "29.8 KG" },
          { name: "Fungicide", qty: "3 KG" },
          { name: "Truti", qty: "10 KG" },
          { name: "Bleaching Powder", qty: "0.2 G" },
          { name: "Rubber", qty: "1 KG" },
          { name: "Roshana Sticker", qty: "20860" }
        ],
        balance: [
          { name: "Roshana Box (Nos)", qty: "2069 nos" },
          { name: "Vaccum Bag 13kg", qty: "747.92 KG" },
          { name: "PE Form 1.5 MM (Nos)", qty: "59313 nos" },
          { name: "Sachets (Nos)", qty: "57617 nos" },
          { name: "Fevicol", qty: "67.5 KG" },
          { name: "Germination Paper", qty: "42.34 KG" },
          { name: "Fungicide", qty: "3 KG" },
          { name: "Truti", qty: "115 KG" },
          { name: "Bleaching Powder", qty: "3 KG" },
          { name: "Rubber", qty: "9 KG" },
          { name: "Roshana Sticker", qty: "110666" }
        ]
      },
      shirpur: {
        inward: [],
        outward: [
          { name: "Roshana Box (Nos)", qty: "1438 nos" },
          { name: "Vaccum Bag 13kg", qty: "65.36 KG" },
          { name: "PE Form 1.5 MM (Nos)", qty: "8628 nos" },
          { name: "Sachets (Nos)", qty: "1438 nos" },
          { name: "Fevicol", qty: "4 KG" },
          { name: "Germination Paper", qty: "28.76 KG" },
          { name: "Fungicide", qty: "3 KG" },
          { name: "Truti", qty: "10 KG" },
          { name: "Bleaching Powder", qty: "0.2 G" },
          { name: "Rubber", qty: "1 KG" },
          { name: "Roshana Sticker", qty: "20132" }
        ],
        balance: [
          { name: "Roshana Box (Nos)", qty: "5036 nos" },
          { name: "Vaccum Bag 13kg", qty: "432.59 KG" },
          { name: "PE Form 1.5 MM (Nos)", qty: "31088 nos" },
          { name: "Sachets (Nos)", qty: "8098 nos" },
          { name: "Fevicol", qty: "101 KG" },
          { name: "Germination Paper", qty: "241.94 KG" },
          { name: "Fungicide", qty: "27 KG" },
          { name: "Truti", qty: "60 KG" },
          { name: "Bleaching Powder", qty: "2.2 G" },
          { name: "Rubber", qty: "7.6 KG" },
          { name: "Roshana Sticker", qty: "779372" }
        ]
      },
      tembhurni: {
        inward: [],
        outward: [],
        balance: [
          { name: "Roshana Box (Nos)", qty: "0 nos" },
          { name: "King White Box", qty: "360 nos" },
          { name: "Haniya Box", qty: "0 nos" },
          { name: "Vaccum Bag 13kg", qty: "480 KG" },
          { name: "Sachets (Nos)", qty: "15000 nos" },
          { name: "Fevicol", qty: "200 KG" },
          { name: "Germination Paper", qty: "800 KG" },
          { name: "Fungicide", qty: "3 KG" },
          { name: "Truti", qty: "80 KG" },
          { name: "Bleaching Powder", qty: "10 KG" },
          { name: "Rubber", qty: "12 KG" },
          { name: "Roshana Sticker", qty: "9 box" },
          { name: "Bandhan Sticker", qty: "1200000 nos" }
        ]
      }
    };

    function showStock(location) {
      const data = stockData[location];
      const contentDiv = document.getElementById('stockContent');
      let html = '';

      if (data.inward?.length) {
        html += `<div class="section-title">Inward</div>`;
        html += `<div class="card-grid">${createCards(data.inward)}</div>`;
      }

      if (data.outward?.length) {
        html += `<div class="section-title">Outward</div>`;
        html += `<div class="card-grid">${createCards(data.outward)}</div>`;
      }

      if (data.balance?.length) {
        html += `<div class="section-title">Balance</div>`;
        html += `<div class="card-grid">${createCards(data.balance)}</div>`;
      }

      contentDiv.innerHTML = html;

      document.querySelectorAll('.sidebar button').forEach(btn => btn.classList.remove('active'));
      document.getElementById(`btn-${location}`).classList.add('active');
    }

    // Default location on load
    window.onload = () => showStock('savda');
  </script>
</body>
</html>
