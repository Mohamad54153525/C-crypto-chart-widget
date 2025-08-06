<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF‑8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Qoutex-Like Widget</title>
  <style>
    body { margin: 0; background: #0f1520; font-family: sans-serif; }
    #buttons { background: #1a2230; padding: 10px; text-align: center; }
    button {
      margin: 0 5px;
      padding: 10px;
      background: #22ab94;
      color: #fff;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    #chart { height: calc(100vh - 50px); }
  </style>
</head>
<body>
  <div id="buttons">
    <button onclick="loadChart('BINANCE:BTCUSDT')">BTC/USD</button>
    <button onclick="loadChart('BINANCE:ETHUSDT')">ETH/USD</button>
    <button onclick="loadChart('FX:EURUSD')">EUR/USD</button>
  </div>
  <div id="chart"></div>

  <script>
    function loadChart(symbol) {
      document.getElementById('chart').innerHTML = '';
      const script = document.createElement('script');
      script.src = "https://s3.tradingview.com/external-embedding/embed-widget-advanced-chart.js";
      script.async = true;
      script.innerHTML = JSON.stringify({
        symbol: symbol,
        interval: "1",
        timezone: "Etc/UTC",
        theme: "dark",
        style: "1",
        locale: "en",
        toolbar_bg: "#f1f3f6",
        enable_publishing: false,
        allow_symbol_change: true,
        autosize: true
      });
      document.getElementById('chart').appendChild(script);
    }

    // Load default
    loadChart('BINANCE:BTCUSDT');
  </script>
</body>
</html>
