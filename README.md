# Blox-Fruit-stock
This site for blox fruit stock right now 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Blox Fruits Stock</title>
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    body {
      background: linear-gradient(to bottom, #0f172a, #111827);
      color: white;
      font-family: Arial, sans-serif;
    }

    .card {
      background: rgba(255,255,255,0.08);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255,255,255,0.1);
      transition: 0.3s;
    }

    .card:hover {
      transform: scale(1.03);
      border-color: #3b82f6;
    }

    .glow {
      text-shadow: 0 0 15px #3b82f6;
    }
  </style>
</head>

<body class="min-h-screen p-5">

  <div class="text-center mb-10">
    <h1 class="text-5xl font-bold glow">
      🍈 BLOX FRUITS STOCK
    </h1>

    <p class="text-gray-300 mt-3">
      Current Dealer & Mirage Stock
    </p>
  </div>

  <div class="max-w-md mx-auto mb-10">
    <div class="card rounded-3xl p-6 text-center">
      <h2 class="text-2xl font-bold mb-3">
        ⏳ Next Refresh
      </h2>

      <div id="timer" class="text-4xl font-bold text-blue-400">
        00:00
      </div>
    </div>
  </div>

  <div class="mb-12">
    <h2 class="text-3xl font-bold mb-6 text-center">
      🛒 Current Stock
    </h2>

    <div id="currentStock"
      class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
    </div>
  </div>

  <div>
    <h2 class="text-3xl font-bold mb-6 text-center">
      🌌 Mirage Stock
    </h2>

    <div id="mirageStock"
      class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
    </div>
  </div>

<script>

const currentStock = [
  {
    name: "Dragon",
    image: "https://static.wikia.nocookie.net/roblox-blox-piece/images/7/7d/DragonFruit.png",
    price: "$3,500,000"
  },
  {
    name: "Leopard",
    image: "https://static.wikia.nocookie.net/roblox-blox-piece/images/f/f9/LeopardFruit.png",
    price: "$5,000,000"
  },
  {
    name: "Dough",
    image: "https://static.wikia.nocookie.net/roblox-blox-piece/images/9/91/DoughFruit.png",
    price: "$2,800,000"
  },
  {
    name: "Spirit",
    image: "https://static.wikia.nocookie.net/roblox-blox-piece/images/e/e2/SpiritFruit.png",
    price: "$3,400,000"
  }
];

const mirageStock = [
  {
    name: "Kitsune",
    image: "https://static.wikia.nocookie.net/roblox-blox-piece/images/0/06/KitsuneFruit.png",
    price: "$8,000,000"
  },
  {
    name: "T-Rex",
    image: "https://static.wikia.nocookie.net/roblox-blox-piece/images/3/3f/T-RexFruit.png",
    price: "$2,700,000"
  },
  {
    name: "Mammoth",
    image: "https://static.wikia.nocookie.net/roblox-blox-piece/images/9/97/MammothFruit.png",
    price: "$2,700,000"
  }
];

function createCard(fruit) {
  return `
    <div class="card rounded-3xl p-5 text-center shadow-lg">
      <img
        src="${fruit.image}"
        alt="${fruit.name}"
        class="w-32 h-32 mx-auto mb-4 object-contain"
      />

      <h3 class="text-2xl font-bold">
        ${fruit.name}
      </h3>

      <p class="text-blue-400 text-xl mt-2">
        ${fruit.price}
      </p>
    </div>
  `;
}

document.getElementById("currentStock").innerHTML =
  currentStock.map(createCard).join("");

document.getElementById("mirageStock").innerHTML =
  mirageStock.map(createCard).join("");

let time = 4 * 60;

function updateTimer() {
  const minutes = Math.floor(time / 60);
  const seconds = time % 60;

  document.getElementById("timer").innerHTML =
    `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;

  if (time > 0) {
    time--;
  } else {
    time = 4 * 60;
  }
}

setInterval(updateTimer, 1000);
updateTimer();

</script>

</body>
</html>
