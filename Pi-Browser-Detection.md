# Pi Browser SDK Detection (Hybrid App Strategy)

A lightweight, non-intrusive way to detect Pi Browser and conditionally render app features.

## ✅ Why this matters

Many Pi apps are now going hybrid — supporting Web2 access (normal browsers) and Web3 features (inside Pi Browser). However, the Pi SDK doesn't provide a bulletproof, built-in method to check if the user is inside Pi Browser.

This logic is critical for:

* showing/hiding QR codes or Pi-only features
* avoiding early Pi.authenticate() calls that trigger scary popups
* giving clean UX across both environments

## The Solution: useIsPiBrowser() Custom Hook (React)

```javascript
// hooks/useIsPiBrowser.js
import { useEffect, useState } from "react";

const useIsPiBrowser = () => {
  const [isInPiBrowser, setIsInPiBrowser] = useState(null);

  useEffect(() => {
    let cancelled = false;

    const detect = async () => {
      const timeout = new Promise((resolve) =>
        setTimeout(() => resolve("timeout"), 3000)
      );

      try {
        if (window?.Pi?.getPiHostAppInfo) {
          const result = await Promise.race([
            window.Pi.getPiHostAppInfo(),
            timeout,
          ]);

          if (!cancelled && result?.hostApp === "pi-browser") {
            setIsInPiBrowser(true);
            return;
          }
        }
      } catch (e) {
        console.warn("❌ Pi SDK detection failed", e);
      }

      // Fallback: User-Agent or Referrer
      const ua = navigator?.userAgent?.toLowerCase() || "";
      const isLikelyPi =
        ua.includes("pibrowser") || document.referrer.includes("minepi.com");

      if (!cancelled) {
        setIsInPiBrowser(isLikelyPi);
      }
    };

    detect();
    return () => {
      cancelled = true;
    };
  }, []);

  return isInPiBrowser; // true | false | null
};

export default useIsPiBrowser;
```

## Vanilla JavaScript Solution

For non-React applications, you can use this vanilla JavaScript approach:

```javascript
// Vanilla JS Pi Browser Detection
async function detectPiBrowser() {
  const timeout = new Promise((resolve) =>
    setTimeout(() => resolve("timeout"), 3000)
  );

  try {
    if (window?.Pi?.getPiHostAppInfo) {
      const result = await Promise.race([
        window.Pi.getPiHostAppInfo(),
        timeout,
      ]);

      if (result?.hostApp === "pi-browser") {
        return true;
      }
    }
  } catch (e) {
    console.warn("❌ Pi SDK detection failed", e);
  }

  // Fallback: User-Agent or Referrer
  const ua = navigator?.userAgent?.toLowerCase() || "";
  return ua.includes("pibrowser") || document.referrer.includes("minepi.com");
}
```

## Example Usage (React)

```javascript
import useIsPiBrowser from "../hooks/useIsPiBrowser";

const PiOnlyBanner = () => {
  const isInPi = useIsPiBrowser();

  if (isInPi === null) return null; // still detecting
  if (!isInPi) {
    return (
      <div>
        <p>This feature is only available in the Pi Browser.</p>
        <a href="https://pinet.com/YOUR_APP_LINK">Open in Pi Browser</a>
      </div>
    );
  }

  return null; // Inside Pi Browser – don't show anything
};

const LoginButton = () => {
  const isInPi = useIsPiBrowser();
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  const handleLogin = async () => {
    if (!isInPi) return;
    
    try {
      const auth = await Pi.authenticate(['payments'], onIncompletePaymentFound);
      setIsLoggedIn(true);
      console.log('Authentication successful:', auth);
    } catch (error) {
      console.error('Authentication failed:', error);
    }
  };

  if (isInPi === null) return <div>Detecting Pi Browser...</div>;
  if (!isInPi) return <PiOnlyBanner />;

  return (
    <button onClick={handleLogin}>
      {isLoggedIn ? 'Logged In' : 'Login with Pi'}
    </button>
  );
};
```

## Example Usage (Vanilla JavaScript)

```javascript
// Wait for page load
document.addEventListener('DOMContentLoaded', async () => {
  const isPiBrowser = await detectPiBrowser();
  
  if (!isPiBrowser) {
    // Show fallback UI
    document.getElementById('pi-features').innerHTML = `
      <div class="fallback-message">
        <p>This feature is only available in the Pi Browser.</p>
        <a href="https://pinet.com/YOUR_APP_LINK">Open in Pi Browser</a>
      </div>
    `;
    return;
  }

  // Enable Pi features
  document.getElementById('login-btn').addEventListener('click', async () => {
    try {
      const auth = await Pi.authenticate(['payments'], onIncompletePaymentFound);
      console.log('Authentication successful:', auth);
    } catch (error) {
      console.error('Authentication failed:', error);
    }
  });
});
```

## Important Tips

* **Don't call Pi.authenticate() on load** — wait for user interaction (like donate, post, etc.)
* **Wrap SDK-based features conditionally** if `isInPiBrowser !== true`
* **Provide fallback UI** for Web2 users (QR code, redirect link, banner, etc.)
* **Use graceful degradation** — show helpful messages instead of broken functionality
* **Test in both environments** — regular browsers and Pi Browser

## Common Patterns

### Conditional Feature Rendering

```javascript
const PaymentButton = () => {
  const isInPi = useIsPiBrowser();

  if (!isInPi) {
    return (
      <div className="qr-fallback">
        <img src="/qr-code.png" alt="Scan with Pi Browser" />
        <p>Scan this QR code with Pi Browser to make a payment</p>
      </div>
    );
  }

  return <button onClick={handlePayment}>Pay with Pi</button>;
};
```

### Progressive Enhancement

```javascript
const App = () => {
  const isInPi = useIsPiBrowser();

  return (
    <div>
      {/* Core functionality available to everyone */}
      <MainContent />
      
      {/* Pi-specific features */}
      {isInPi && <PiFeatures />}
      
      {/* Fallback for non-Pi browsers */}
      {isInPi === false && <WebFallback />}
    </div>
  );
};
```

## Final Words

Hybrid apps are the bridge to Pi's mainstream adoption. Smart SDK detection avoids bad UX and keeps your app clean.

## Need a jumpstart?

Head to [pi-sdk-starter](https://github.com/cross555/pi-sdk-starter) — a complete template with essential features like Donate, Connect Wallet, and Ad Rewards already wired up. Plug it in, customize, and ship faster.

## See Also

* [SDK Reference](SDK-Reference) - Complete Pi SDK documentation
* [Authorization](Authorization) - User authentication patterns
* [Payments Overview and Workflow](Payments-Overview-and-Workflow) - Payment integration guide
