# Pi Payments: Overview and Workflow

**What are Pi Payments?**

* Pi Payments simplify interactions with the Pi blockchain for in-app transactions.
* They ensure synchronization between your app, the Pi blockchain, and Pi servers.
* They provide a secure framework for developers, confirming that Pioneers have actually completed transactions.

## 🔄 Hybrid App Support

**Important:** Pi Payments only work within Pi Browser. For hybrid applications that support both Web2 and Web3 environments:

* **Detect Pi Browser first** using [Pi Browser Detection](Pi-Browser-Detection) guide
* **Show payment options only in Pi Browser** - hide payment buttons in regular browsers
* **Provide fallback UI** for non-Pi Browser users (QR codes, Pi Browser download links, etc.)
* **Never call payment methods** in regular browsers to avoid errors

### Hybrid Payment Example

```javascript
// ✅ Hybrid payment approach
async function initializePayments() {
  const isPiBrowser = await detectPiBrowser();
  
  if (!isPiBrowser) {
    // Show fallback UI
    document.getElementById('payment-section').innerHTML = `
      <div class="payment-fallback">
        <h3>Payments available in Pi Browser</h3>
        <img src="/qr-code.png" alt="Scan with Pi Browser" />
        <p>Scan this QR code with Pi Browser to make payments</p>
        <a href="https://pinet.com/YOUR_APP">Open in Pi Browser</a>
      </div>
    `;
    return;
  }

  // Only show payment buttons in Pi Browser
  showPaymentOptions();
}

async function handlePayment() {
  // This function only gets called in Pi Browser
  const payment = await Pi.createPayment({
    amount: 1.0,
    memo: "Payment for premium features",
    metadata: { itemId: "premium_upgrade" },
  }, {
    onReadyForServerApproval: function(paymentId) {
      // Send to your server for approval
    },
    onReadyForServerCompletion: function(paymentId, txid) {
      // Send to your server for completion
    },
    onCancel: function(paymentId) {
      console.log("Payment cancelled:", paymentId);
    },
    onError: function(error, payment) {
      console.error("Payment error:", error);
    }
  });
}
```

**Payment Flow: Key Phases**

1. **Creation and Server-Side Approval**
   * Your app frontend creates the payment.
   * The JavaScript SDK obtains a PaymentID.
   * Your server approves the payment via the `/approve` API call, enabling the Pioneer to proceed.

2. **Pioneer Interaction and Blockchain Transaction**
   * Pioneer confirms, signs, and submits the transaction.
   * The blockchain processes the transaction.
   * Pi Apps Platform and Pi Wallet handle this phase.

3. **Server-Side Completion**
   * Pi Servers submit the transaction to the blockchain.
   * The SDK provides your app with a TxID (transaction ID).
   * Your server completes the payment via the `/complete` API endpoint, verifying the transaction's success.
   * The payment flow closes.

**Payment Flow Diagram**

![](https://pi-apps.github.io/community-developer-guide/assets/images/transparentBackground_pi_payment_flow_diagram.png)

**Security**

* **Crucial:** Complete payments within your app *only* after successful Server-Side Completion, indicated by a 200 response code from the `/complete` API call. 
* Failure to do so opens your app to potential fraud by malicious users. 

**Developer Responsibilities**

* Implementing the frontend to server communication for PaymentID and TxID.
* Using the Pi SDK's `createPayment`, `onReadyForServerApproval`, and `onReadyForServerCompletion` functions.
* Making the necessary `/approve` and `/complete` API calls from your server.
* Updating your app interface to reflect payment status for the Pioneer.