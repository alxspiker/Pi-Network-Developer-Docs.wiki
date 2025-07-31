# Pi Network SDK Examples

This page contains updated examples that demonstrate best practices for Pi Network SDK integration, including proper Pi Browser detection for hybrid applications.

## 🔄 What's Updated

All examples have been updated to implement the Pi Browser detection pattern from the [Pi Browser Detection Guide](Pi-Browser-Detection).

### Key Improvements

* ✅ **No more immediate authentication** - Apps now wait for user interaction
* ✅ **Pi Browser detection** - Smart detection using `Pi.getPiHostAppInfo()` with fallbacks
* ✅ **Graceful fallbacks** - Clean UI for non-Pi Browser users
* ✅ **Better UX** - No scary authentication popups in regular browsers

## 📁 Examples

### 1. Basic Login and Pay

**Before:** Called `Pi.authenticate()` immediately on page load
**After:** Detects Pi Browser first, shows login button only in Pi Browser, provides fallback UI for regular browsers

```javascript
// Updated basic-login-and-pay/app.js
async function initApp() {
  const isPiBrowser = await detectPiBrowser();
  
  if (!isPiBrowser) {
    document.getElementById('app').innerHTML = `
      <div class="fallback">
        <h2>Pi Login Available in Pi Browser</h2>
        <p>For full functionality, open this app in Pi Browser:</p>
        <a href="https://pinet.com/YOUR_APP">Open in Pi Browser</a>
      </div>
    `;
    return;
  }

  // Show Pi Browser-specific UI
  document.getElementById('login-btn').style.display = 'block';
  document.getElementById('login-btn').onclick = handleLogin;
}

async function handleLogin() {
  try {
    const auth = await Pi.authenticate(['payments'], onIncompletePaymentFound);
    document.getElementById('user-info').textContent = `Welcome, ${auth.user.uid}!`;
    document.getElementById('pay-btn').style.display = 'block';
  } catch (error) {
    console.error('Login failed:', error);
  }
}

async function detectPiBrowser() {
  const timeout = new Promise(resolve => setTimeout(() => resolve("timeout"), 3000));
  
  try {
    if (window?.Pi?.getPiHostAppInfo) {
      const result = await Promise.race([window.Pi.getPiHostAppInfo(), timeout]);
      return result?.hostApp === "pi-browser";
    }
  } catch (e) {
    console.warn("Pi SDK detection failed", e);
  }

  const ua = navigator?.userAgent?.toLowerCase() || "";
  return ua.includes("pibrowser") || document.referrer.includes("minepi.com");
}

function onIncompletePaymentFound(payment) {
  console.log("Found incomplete payment:", payment);
}

// Initialize app
document.addEventListener('DOMContentLoaded', initApp);
```

### 2. Python Login Pay Subscriptions

**Before:** Auto-login on page load
**After:** Detects Pi Browser, shows login button for Pi users, provides fallback message for regular browsers

```javascript
// Updated python-login-pay-subscriptions/static/app.js
class PiApp {
  constructor() {
    this.user = null;
    this.init();
  }

  async init() {
    const isPiBrowser = await this.detectPiBrowser();
    
    if (!isPiBrowser) {
      this.showFallbackUI();
      return;
    }

    this.setupPiUI();
  }

  showFallbackUI() {
    document.body.innerHTML = `
      <div class="container">
        <h1>Pi Subscription Service</h1>
        <div class="fallback-message">
          <h2>Available in Pi Browser</h2>
          <p>This subscription service requires Pi Browser for secure payments.</p>
          <div class="qr-code">
            <img src="/static/qr-code.png" alt="Scan with Pi Browser" />
            <p>Scan this QR code with Pi Browser</p>
          </div>
          <a href="https://pinet.com/YOUR_APP" class="pi-button">Open in Pi Browser</a>
        </div>
      </div>
    `;
  }

  setupPiUI() {
    document.getElementById('login-btn').style.display = 'block';
    document.getElementById('login-btn').onclick = () => this.handleLogin();
  }

  async handleLogin() {
    try {
      const auth = await Pi.authenticate(['payments'], (payment) => {
        console.log("Incomplete payment found:", payment);
      });
      
      this.user = auth.user;
      this.updateUIForLoggedInUser();
    } catch (error) {
      console.error('Authentication failed:', error);
    }
  }

  async detectPiBrowser() {
    const timeout = new Promise(resolve => 
      setTimeout(() => resolve("timeout"), 3000)
    );

    try {
      if (window?.Pi?.getPiHostAppInfo) {
        const result = await Promise.race([window.Pi.getPiHostAppInfo(), timeout]);
        return result?.hostApp === "pi-browser";
      }
    } catch (e) {
      console.warn("Pi SDK detection failed", e);
    }

    const ua = navigator?.userAgent?.toLowerCase() || "";
    return ua.includes("pibrowser") || document.referrer.includes("minepi.com");
  }

  updateUIForLoggedInUser() {
    document.getElementById('user-section').innerHTML = `
      <h2>Welcome, ${this.user.uid}!</h2>
      <button onclick="app.subscribe()">Subscribe for 5π</button>
    `;
  }

  async subscribe() {
    const payment = await Pi.createPayment({
      amount: 5,
      memo: "Monthly subscription",
      metadata: { type: "subscription" }
    }, {
      onReadyForServerApproval: (paymentId) => {
        // Send to Flask backend
        fetch('/approve_payment', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ paymentId })
        });
      },
      onReadyForServerCompletion: (paymentId, txid) => {
        fetch('/complete_payment', {
          method: 'POST', 
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ paymentId, txid })
        });
      }
    });
  }
}

const app = new PiApp();
```

### 3. Pi Network SDK Example

**Before:** All SDK functions available without detection
**After:** Detects Pi Browser, hides SDK features in regular browsers, shows clear warning message

```html
<!-- Updated Pi-Network-SDK-Example/index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Pi Network SDK Example</title>
    <script src="https://sdk.minepi.com/pi-sdk.js"></script>
</head>
<body>
    <div id="app">
        <h1>Pi Network SDK Example</h1>
        <div id="detection-status">Detecting Pi Browser...</div>
        <div id="pi-features" style="display: none;">
            <button id="auth-btn">Authenticate</button>
            <button id="payment-btn" style="display: none;">Make Payment</button>
            <div id="user-info"></div>
        </div>
        <div id="fallback-ui" style="display: none;">
            <h2>Pi Network Features</h2>
            <p>This example showcases Pi Network SDK features that are available in Pi Browser.</p>
            <div class="feature-list">
                <h3>Available Features:</h3>
                <ul>
                    <li>✅ User Authentication</li>
                    <li>✅ Pi Payments</li>
                    <li>✅ App Info Access</li>
                    <li>✅ Conversation API</li>
                </ul>
            </div>
            <div class="cta">
                <p><strong>To try these features:</strong></p>
                <a href="https://pinet.com/YOUR_APP" class="pi-button">Open in Pi Browser</a>
            </div>
        </div>
    </div>

    <script>
        Pi.init({ version: "2.0", sandbox: true });

        async function initializeApp() {
            const isPiBrowser = await detectPiBrowser();
            
            document.getElementById('detection-status').textContent = 
                isPiBrowser ? '✅ Pi Browser Detected' : '❌ Regular Browser Detected';

            if (!isPiBrowser) {
                document.getElementById('fallback-ui').style.display = 'block';
                return;
            }

            // Show Pi features
            document.getElementById('pi-features').style.display = 'block';
            setupPiFeatures();
        }

        function setupPiFeatures() {
            document.getElementById('auth-btn').onclick = async () => {
                try {
                    const auth = await Pi.authenticate(['payments'], onIncompletePaymentFound);
                    document.getElementById('user-info').innerHTML = `
                        <h3>Authenticated User:</h3>
                        <p>UID: ${auth.user.uid}</p>
                    `;
                    document.getElementById('payment-btn').style.display = 'block';
                } catch (error) {
                    console.error('Authentication failed:', error);
                }
            };

            document.getElementById('payment-btn').onclick = async () => {
                const payment = await Pi.createPayment({
                    amount: 1,
                    memo: "Test payment",
                    metadata: { example: true }
                }, {
                    onReadyForServerApproval: (paymentId) => {
                        console.log('Payment ready for approval:', paymentId);
                    },
                    onReadyForServerCompletion: (paymentId, txid) => {
                        console.log('Payment completed:', paymentId, txid);
                    }
                });
            };
        }

        async function detectPiBrowser() {
            const timeout = new Promise(resolve => 
                setTimeout(() => resolve("timeout"), 3000)
            );

            try {
                if (window?.Pi?.getPiHostAppInfo) {
                    const result = await Promise.race([window.Pi.getPiHostAppInfo(), timeout]);
                    return result?.hostApp === "pi-browser";
                }
            } catch (e) {
                console.warn("Pi SDK detection failed", e);
            }

            const ua = navigator?.userAgent?.toLowerCase() || "";
            return ua.includes("pibrowser") || document.referrer.includes("minepi.com");
        }

        function onIncompletePaymentFound(payment) {
            console.log("Found incomplete payment:", payment);
        }

        // Initialize app when DOM is ready
        document.addEventListener('DOMContentLoaded', initializeApp);
    </script>

    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .fallback-ui { background: #f5f5f5; padding: 20px; border-radius: 8px; }
        .feature-list { margin: 20px 0; }
        .cta { margin-top: 20px; }
        .pi-button { 
            display: inline-block; 
            background: #7b2cbf; 
            color: white; 
            padding: 12px 24px; 
            text-decoration: none; 
            border-radius: 6px; 
            font-weight: bold;
        }
        #detection-status { 
            padding: 10px; 
            margin: 10px 0; 
            border-radius: 4px; 
            background: #e3f2fd; 
        }
    </style>
</body>
</html>
```

## 🛠️ Utility Functions

### Pi Browser Detection Utility

```javascript
// utils/pi-browser-detection.js
class PiBrowserDetection {
  // Async function to detect Pi Browser
  static async detectPiBrowser() {
    const timeout = new Promise(resolve => 
      setTimeout(() => resolve("timeout"), 3000)
    );

    try {
      if (window?.Pi?.getPiHostAppInfo) {
        const result = await Promise.race([window.Pi.getPiHostAppInfo(), timeout]);
        return result?.hostApp === "pi-browser";
      }
    } catch (e) {
      console.warn("❌ Pi SDK detection failed", e);
    }

    // Fallback: User-Agent or Referrer
    const ua = navigator?.userAgent?.toLowerCase() || "";
    return ua.includes("pibrowser") || document.referrer.includes("minepi.com");
  }

  // Helper to create fallback UI elements
  static createFallbackUI(appLink = "https://pinet.com/YOUR_APP") {
    return `
      <div class="pi-fallback">
        <h3>Pi Features Available in Pi Browser</h3>
        <p>For full functionality, open this app in Pi Browser:</p>
        <a href="${appLink}" class="pi-button">Open in Pi Browser</a>
      </div>
    `;
  }

  // React-style hook simulation for vanilla JS
  static createHook() {
    let isInPiBrowser = null;
    let listeners = [];

    const notify = () => listeners.forEach(fn => fn(isInPiBrowser));
    
    const detect = async () => {
      isInPiBrowser = await this.detectPiBrowser();
      notify();
    };

    const subscribe = (callback) => {
      listeners.push(callback);
      if (isInPiBrowser !== null) callback(isInPiBrowser);
      return () => listeners = listeners.filter(fn => fn !== callback);
    };

    detect();
    return { subscribe, getCurrentValue: () => isInPiBrowser };
  }
}

// Export for use in other files
window.PiBrowserDetection = PiBrowserDetection;
```

## 🎯 Benefits

* ✅ **Hybrid App Support** - Works in both Web2 and Web3 environments
* ✅ **Clean UX** - No confusing popups in regular browsers
* ✅ **Proper Authentication Flow** - User-initiated login only
* ✅ **Fallback UI** - Clear messaging for non-Pi Browser users
* ✅ **Production Ready** - Includes proper cleanup and error handling

## 🚀 Usage Pattern

```javascript
// 1. Detect Pi Browser
const isPiBrowser = await detectPiBrowser();

// 2. Show appropriate UI
if (!isPiBrowser) {
    // Show fallback UI
    showFallbackMessage();
    return;
}

// 3. Only then enable Pi features
enablePiFeatures();
```

This pattern ensures your Pi Network apps work smoothly across all environments while providing the best possible experience for Pi Browser users.

## See Also

* [Pi Browser Detection](Pi-Browser-Detection) - Complete detection guide
* [SDK Reference](SDK-Reference) - Full SDK documentation
* [Authorization](Authorization) - Authentication patterns
* [Payments Overview and Workflow](Payments-Overview-and-Workflow) - Payment integration
