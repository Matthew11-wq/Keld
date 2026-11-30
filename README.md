
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Incoming Transaction</title>
<style>
  body {
    font-family: 'Segoe UI', Arial, sans-serif;
    background: #f4f6f9;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
  }
  .card {
    background: #fff;
    border-radius: 12px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.08);
    padding: 40px 50px;
    width: 420px;
    text-align: center;
  }
  .bank-logo {
    font-size: 22px;
    font-weight: 700;
    color: #0a4d8c;
    margin-bottom: 25px;
    letter-spacing: 1px;
  }
  h2 {
    color: #333;
    margin-bottom: 10px;
  }
  .amount {
    font-size: 36px;
    font-weight: 700;
    color: #1a7f37;
    margin: 20px 0;
  }
  .details {
    text-align: left;
    background: #f9fafb;
    padding: 15px;
    border-radius: 8px;
    margin: 20px 0;
    font-size: 14px;
    color: #555;
  }
  .details div { margin: 6px 0; }
  button {
    background: #0a4d8c;
    color: #fff;
    border: none;
    padding: 12px 30px;
    border-radius: 6px;
    font-size: 16px;
    cursor: pointer;
    width: 100%;
    transition: background 0.2s;
  }
  button:hover { background: #083a6b; }
  button:disabled { background: #888; cursor: not-allowed; }
  .spinner {
    display: none;
    margin: 20px auto;
    border: 4px solid #eee;
    border-top: 4px solid #0a4d8c;
    border-radius: 50%;
    width: 36px;
    height: 36px;
    animation: spin 1s linear infinite;
  }
  @keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }
  .error {
    display: none;
    margin-top: 20px;
    background: #fdecea;
    color: #a12622;
    border: 1px solid #f5c2c0;
    padding: 15px;
    border-radius: 8px;
    text-align: left;
    font-size: 14px;
  }
  .error strong { display: block; margin-bottom: 6px; }
</style>
</head>
<body>
  <div class="card">
    <div class="bank-logo">◆ SECURE BANK</div>
    <h2>Incoming Transaction</h2>
    <p>You are about to receive a transfer:</p>
    <div class="amount">€ 421,437.00</div>
    <div class="details">
      <div><strong>From:</strong> International Settlement Account</div>
      <div><strong>Reference:</strong> TRX-884019-EU</div>
      <div><strong>Currency:</strong> EUR</div>
      <div><strong>Status:</strong> Pending confirmation</div>
    </div>
    <button id="receiveBtn" onclick="receiveTransaction()">Receive Transaction</button>
    <div class="spinner" id="spinner"></div>
    <div class="error" id="error">
      <strong>⚠ Transaction Failed</strong>
      The incoming transfer has been flagged by our anti-fraud monitoring system.
      Clearance from international fraud databases is required before funds can be released.
      Please contact your account manager to initiate the clearance procedure.
    </div>
  </div>

<script>
  function receiveTransaction() {
    const btn = document.getElementById('receiveBtn');
    const spinner = document.getElementById('spinner');
    const error = document.getElementById('error');

    btn.disabled = true;
    btn.innerText = "Processing...";
    spinner.style.display = "block";
    error.style.display = "none";

    setTimeout(() => {
      spinner.style.display = "none";
      error.style.display = "block";
      btn.innerText = "Transaction Blocked";
    }, 3500);
  }
</script>
</body>
</html>
