<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Bitcoin Price Tracker</title>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>

<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    background: #0b1020;
    color: #e8ecf7;
    min-height: 100vh;
  }
  .app {
    max-width: 900px;
    margin: 0 auto;
    padding: 24px;
  }
  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    margin-bottom: 20px;
  }
  h1 {
    font-size: 24px;
    margin: 0;
    color: #f7931a;
  }
  .status {
    font-size: 13px;
    color: #9aa7bd;
  }
  .card {
    background: #121a2f;
    border: 1px solid #22304f;
    border-radius: 16px;
    padding: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,.25);
  }
  .price-row {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-end;
    justify-content: space-between;
    gap: 12px;
  }
  .btc-price {
    font-size: 44px;
    font-weight: 800;
    letter-spacing: -1px;
  }
  .change {
    font-size: 18px;
    font-weight: 700;
  }
  .up { color: #31d158; }
  .down { color: #ff5d5d; }
  .meta {
    margin-top: 8px;
    font-size: 13px;
    color: #9aa7bd;
  }
  .controls {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin: 18px 0;
  }
  button {
    background: #f7931a;
    border: none;
    color: #10131c;
    padding: 10px 16px;
    border-radius: 10px;
    font-weight: 700;
    cursor: pointer;
  }
  button.secondary {
    background: #22304f;
    color: #e8ecf7;
  }
  button:disabled {
    opacity: .55;
    cursor: not-allowed;
  }
  .chart-wrap {
    position: relative;
    height: 380px;
  }
  .error {
    margin-top: 12px;
    color: #ff8a8a;
    font-size: 14px;
  }
  footer {
    margin-top: 16px;
    font-size: 12px;
    color: #74809a;
    text-align: center;
  }
</style>
</head>

<body>
<div class="app">
  <header>
    <h1>Bitcoin Price Tracker</h1>
    <div class="status" id="status">Loading…</div>
  </header>

  <section class="card" id="tracker">
    <div class="price-row">
      <div>
        <div class="btc-price" id="price">—</div>
        <div class="meta">BTC / USD</div>
      </div>
      <div>
        <div class="change" id="change">—</div>
        <div class="meta">24-hour change</div>
      </div>
    </div>

    <div class="controls">
      <button class="secondary" data-range="1">24 hours</button>
      <button class="secondary" data-range="7">7 days</button>
      <button class="secondary" data-range="30">30 days</button>
      <button class="secondary" data-range="90">90 days</button>
      <button class="secondary" data-range="365">1 year</button>
      <button id="refresh">Refresh</button>
      <button id="screenshot">Save chart image</button>
    </div>

    <div class="chart-wrap">
      <canvas id="btcChart"></canvas>
    </div>

    <div class="error" id="error"></div>
  </section>

  <footer>
    Price data from CoinGecko. For information only — not financial advice.
  </footer>
</div>

<script>
const API_BASE = "https://api.coingecko.com/api/v3";
const priceEl = document.getElementById("price");
const changeEl = document.getElementById("change");
const statusEl = document.getElementById("status");
const errorEl = document.getElementById("error");
const refreshBtn = document.getElementById("refresh");
const screenshotBtn = document.getElementById("screenshot");

let chart = null;
let selectedDays = 7;

const chartColors = {
  line: "#f7931a",
  fill: "rgba(247, 147, 26, 0.18)",
  grid: "rgba(255,255,255,0.08)",
  text: "#9aa7bd"
};

function formatMoney(value) {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD",
    maximumFractionDigits: 2
  }).format(value);
}

function formatCompact(value) {
  return new Intl.NumberFormat("en-US", {
    notation: "compact",
    maximumFractionDigits: 1
  }).format(value);
}

function setStatus(text) {
  statusEl.textContent = text;
}

function showError(message) {
  errorEl.textContent = message;
}

function clearError() {
  errorEl.textContent = "";
}

async function loadCurrentPrice() {
  const url = `${API_BASE}/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true&include_last_updated_at=true`;
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`Could not load current price (${response.status})`);
  }

  const data = await response.json();
  const btc = data.bitcoin;

  if (!btc || typeof btc.usd !== "number") {
    throw new Error("Price data was unavailable.");
  }

  priceEl.textContent = formatMoney(btc.usd);

  const change = btc.usd_24h_change;
  if (typeof change === "number") {
    const direction = change >= 0 ? "▲" : "▼";
    changeEl.textContent = `${direction} ${Math.abs(change).toFixed(2)}%`;
    changeEl.className = `change ${change >= 0 ? "up" : "down"}`;
  } else {
    changeEl.textContent = "—";
    changeEl.className = "change";
  }

  if (btc.last_updated_at) {
    const updated = new Date(btc.last_updated_at * 1000);
    setStatus(`Updated ${updated.toLocaleTimeString()}`);
  }
}

async function loadChart() {
  const url = `${API_BASE}/coins/bitcoin/market_chart?vs_currency=usd&days=${selectedDays}`;
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`Could not load chart data (${response.status})`);
  }

  const data = await response.json();
  const prices = data.prices || [];

  if (!prices.length) {
    throw new Error("No chart data was returned.");
  }

  const labels = prices.map(([timestamp]) => {
    const date = new Date(timestamp);
    return selectedDays <= 1
      ? date.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })
      : date.toLocaleDateString([], { month: "short", day: "numeric" });
  });

  const values = prices.map(([, price]) => price);

  if (chart) {
    chart.data.labels = labels;
    chart.data.datasets[0].data = values;
    chart.update();
    return;
  }

  const ctx = document.getElementById("btcChart").getContext("2d");

  chart = new Chart(ctx, {
    type: "line",
    data: {
      labels,
      datasets: [{
        label: "BTC/USD",
        data: values,
        borderColor: chartColors.line,
        backgroundColor: chartColors.fill,
        borderWidth: 2,
        fill: true,
        pointRadius: 0,
        tension: 0.25
      }]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      interaction: {
        mode: "index",
        intersect: false
      },
      plugins: {
        legend: { display: false },
        tooltip: {
          callbacks: {
            label: context => `BTC: ${formatMoney(context.parsed.y)}`
          }
        }
      },
      scales: {
        x: {
          grid: { color: chartColors.grid },
          ticks: { color: chartColors.text, maxTicksLimit: 8 }
        },
        y: {
          grid: { color: chartColors.grid },
          ticks: {
            color: chartColors.text,
            callback: value => "$" + formatCompact(value)
          }
        }
      }
    }
  });
}

async function refresh() {
  refreshBtn.disabled = true;
  screenshotBtn.disabled = true;
  setStatus("Updating…");
  clearError();

  try {
    await Promise.all([loadCurrentPrice(), loadChart()]);
    setStatus(`Updated ${new Date().toLocaleTimeString()}`);
  } catch (err) {
    console.error(err);
    showError(err.message || "Something went wrong while loading Bitcoin data.");
    setStatus("Update failed");
  } finally {
    refreshBtn.disabled = false;
    screenshotBtn.disabled = false;
  }
}

async function saveImage() {
  screenshotBtn.disabled = true;
  screenshotBtn.textContent = "Creating image…";

  try {
    const canvas = await html2canvas(document.getElementById("tracker"), {
      backgroundColor: "#121a2f",
      scale: 2,
      useCORS: true
    });

    const link = document.createElement("a");
    link.download = `bitcoin-tracker-${new Date().toISOString().slice(0, 10)}.png`;
    link.href = canvas.toDataURL("image/png");
    link.click();
  } catch (err) {
    console.error(err);
    showError("Could not create the image. Try again or take a browser screenshot.");
  } finally {
    screenshotBtn.disabled = false;
    screenshotBtn.textContent = "Save chart image";
  }
}

document.querySelectorAll("[data-range]").forEach(button => {
  button.addEventListener("click", () => {
    selectedDays = Number(button.dataset.range);
    refresh();
  });
});

refreshBtn.addEventListener("click", refresh);
screenshotBtn.addEventListener("click", saveImage);

refresh();
setInterval(refresh, 60000);
</script>
</body>
</html>
# bitcoin-tracker-