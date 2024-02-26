<span _ngcontent-ng-c2922335065="" class="ai-markdown-artifact-renderer ng-star-inserted" sandboxuid="0"><p sandboxuid="0"><strong sandboxuid="0">Pi Network SDK Reference</strong></p>
<p sandboxuid="0"><strong sandboxuid="0">Table of Contents</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><a href="#Introduction" sandboxuid="0">Introduction</a></li>
<li sandboxuid="0"><a href="#Installation" sandboxuid="0">Installation</a></li>
<li sandboxuid="0"><a href="#Usage" sandboxuid="0">Usage</a></li>
<li sandboxuid="0"><a href="#Sandbox-Environment" sandboxuid="0">Sandbox Environment</a></li>
<li sandboxuid="0"><a href="#Functions-and-Methods" sandboxuid="0">Functions and Methods</a></li>
<li sandboxuid="0"><a href="#code-examples" sandboxuid="0">Functions and Methods</a></li>
</ul>
<h2 sandboxuid="0">Introduction</h2>
<p sandboxuid="0">The Pi Network SDK is a JavaScript library that allows developers to integrate Pi Network features into their web applications. The SDK provides a set of methods that can be used to authenticate users, create payments, open share dialogs, and more.</p>
<h2 sandboxuid="0">Installation</h2>
<p sandboxuid="0">To install the Pi Network SDK, add the following script tag to your HTML document:</p>
<pre sandboxuid="0"><code class="language-html" sandboxuid="0">&lt;script src="https://sdk.minepi.com/pi-sdk.js"&gt;&lt;/script&gt;
</code></pre>
<h2 sandboxuid="0">Usage</h2>
<p sandboxuid="0">Once the SDK is installed, you can initialize Pi:</p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.init({ version: "2.0", sandbox: false }); //Set sandbox to true if deploying in a sandbox enviroment
</code></pre>
<p sandboxuid="0">The <code sandboxuid="0">Pi</code> class provides a number of methods that can be used to interact with Pi Network. For example, to authenticate a user, you can use the <code sandboxuid="0">authenticate</code> method:</p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.authenticate(['payments'], (error, result) =&gt; {
  if (error) {
    // Handle the error
  } else {
    // The user has been authenticated
  }
});
</code></pre>
<h2 sandboxuid="0">Sandbox Environment</h2>
<p sandboxuid="0">(Development)</p>
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Purpose:</strong> The sandbox allows you to test and develop your app in a simulated environment before deploying it to production.</li>
<li sandboxuid="0"><strong sandboxuid="0">Configuration:</strong>
<ul sandboxuid="0">
<li sandboxuid="0">Set the <code sandboxuid="0">sandbox: true</code> flag in your SDK initialization.</li>
<li sandboxuid="0">Obtain your Sandbox URL from the Developer Portal.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Sandbox Authorization:</strong> Follow these steps:
<ol sandboxuid="0">
<li sandboxuid="0">Open the Pi App on your mobile device.</li>
<li sandboxuid="0">Navigate to Pi Utilities.</li>
<li sandboxuid="0">Click "Authorize Sandbox" and follow the instructions.</li>
</ol>
</li>
</ul>
<h2 sandboxuid="0">Functions and Methods</h2>
<p sandboxuid="0"><strong sandboxuid="0">Authentication</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.authenticate(scopes, callback)</code>: Authenticates the user and returns a promise that resolves to an object containing the user's data and an access token.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">scopes</code>: An array of scopes to request.</li>
<li sandboxuid="0"><code sandboxuid="0">callback</code>: A callback function that is called with the error and result of the authentication.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to an object containing the user's data and an access token.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.Error.auth(errorMessage)</code>: Reports an authentication error to the Pi Network platform.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">errorMessage</code>: The error message to report.</li>
</ul>
</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.Error.unknown(errorMessage)</code>: Reports an unknown error to the Pi Network platform.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">errorMessage</code>: The error message to report.</li>
</ul>
</li>
</ul>
</li>
</ul>
<p sandboxuid="0"><strong sandboxuid="0">App Presence</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.checkUserHasMiningApp()</code>: Checks if the user has the Pi Mining App installed.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to a boolean indicating whether the user has the Pi Mining App installed.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.checkUserHasPiBrowser()</code>: Checks if the user has the Pi Browser installed.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to a boolean indicating whether the user has the Pi Browser installed.</li>
</ul>
</li>
</ul>
<p sandboxuid="0"><strong sandboxuid="0">Clipboard</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.copyText(text)</code>: Copies the specified text to the clipboard.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">text</code>: The text to copy.</li>
</ul>
</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">callback</code>: A callback function that is called when the text has been copied.</li>
</ul>
<p sandboxuid="0"><strong sandboxuid="0">Payments</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.Payments.preparePaymentFlow(paymentData)</code>: Prepares a payment flow.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">paymentData</code>: The payment data.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to the payment ID.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.Payments.startPaymentFlow(paymentId)</code>: Starts a payment flow.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">paymentId</code>: The payment ID.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves when the payment flow has been started.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.Payments.waitForTransaction(paymentId)</code>: Waits for a transaction to complete.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">paymentId</code>: The payment ID.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to the transaction details.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.Payments.showPrePaymentError(errorMessage)</code>: Shows a pre-payment error.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">errorMessage</code>: The error message to show.</li>
</ul>
</li>
</ul>
</li>
</ul>
<p sandboxuid="0"><strong sandboxuid="0">App Info</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.getPiHostAppName()</code>: Gets the name of the Pi host app.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> The name of the Pi host app.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.getPiHostAppInfo()</code>: Gets information about the Pi host app.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to an object containing the information about the Pi host app.</li>
</ul>
</li>
</ul>
<p sandboxuid="0"><strong sandboxuid="0">Initialization</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.init(options)</code>: Initializes the SDK.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">options</code>: The initialization options.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves when the SDK has been initialized.</li>
</ul>
</li>
</ul>
<p sandboxuid="0"><strong sandboxuid="0">Features</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.nativeFeaturesList()</code>: Gets a list of the native features that are supported by the SDK.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to a list of the native features that are supported by the SDK.</li>
</ul>
</li>
</ul>
<p sandboxuid="0"><strong sandboxuid="0">User Actions</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.openConversation(conversationId)</code>: Opens a conversation with the specified conversation ID.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">conversationId</code>: The conversation ID.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves when the conversation has been opened.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.openShareDialog(title, sharingMessage)</code>: Opens a share dialog with the specified title and sharing message.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">title</code>: The title of the share dialog.</li>
<li sandboxuid="0"><code sandboxuid="0">sharingMessage</code>: The sharing message.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves when the share dialog has been opened.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.openUrlInSystemBrowser(url)</code>: Opens the specified URL in the system browser.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">url</code>: The URL to open.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves when the URL has been opened.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.requestPermission(permission)</code>: Requests the specified permission.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">permission</code>: The permission to request.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to a boolean indicating whether the permission was granted.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.scanQrCode(config)</code>: Scans a QR code.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">config</code>: The configuration object.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to the scanned data.</li>
</ul>
</li>
</ul>
<p sandboxuid="0"><strong sandboxuid="0">SDK</strong></p>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.communicationInformationRequest()</code>: Requests communication information from the host app.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to an object containing the communication information.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.setThirdPartyAppUserId(userId)</code>: Sets the third-party app user ID.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">userId</code>: The third-party app user ID.</li>
</ul>
</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.decideCallbackRetrial(callbackId, shouldRetry)</code>: Decides whether to retry a callback.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">callbackId</code>: The callback ID.</li>
<li sandboxuid="0"><code sandboxuid="0">shouldRetry</code>: Whether to retry the callback.</li>
</ul>
</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.openConsentModal()</code>: Opens the consent modal.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.requestHostAppInfo()</code>: Requests information about the host app.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to an object containing the information about the host app.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.checkNativeFeatures()</code>: Checks for native features.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong> None</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to a list of the native features that are supported by the SDK.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.requestNativePermission(permission)</code>: Requests a native permission.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">permission</code>: The permission to request.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to a boolean indicating whether the permission was granted.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.isAdReady(type)</code>: Checks if an ad is ready to be shown.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">type</code>: The type of ad.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to a boolean indicating whether the ad is ready to be shown.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.requestAd(type)</code>: Requests an ad.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">type</code>: The type of ad.</li>
</ul>
</li>
<li sandboxuid="0"><strong sandboxuid="0">Returns:</strong> A promise that resolves to an ad object.</li>
</ul>
</li>
<li sandboxuid="0"><code sandboxuid="0">Pi.SDK.showAd(type)</code>: Shows an ad.
<ul sandboxuid="0">
<li sandboxuid="0"><strong sandboxuid="0">Parameters:</strong>
<ul sandboxuid="0">
<li sandboxuid="0"><code sandboxuid="0">type</code>: The type of ad.</li>
</ul>
</li>
</ul>
</li>
</ul>
</span>
<h2 sandboxuid="0">Code Examples</h2>
<p sandboxuid="0"><strong sandboxuid="0">Authenticate a user:</strong></p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.authenticate(['payments'], (error, result) =&gt; {
  if (error) {
    // Handle the error
  } else {
    // The user has been authenticated
  }
});
</code></pre>
<p sandboxuid="0"><strong sandboxuid="0">Create a payment:</strong></p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.Payments.createPayment({
  amount: 100,
  currency: 'USD',
  description: 'Test payment'
}, (error, result) =&gt; {
  if (error) {
    // Handle the error
  } else {
    // The payment has been created
  }
});
</code></pre>
<p sandboxuid="0"><strong sandboxuid="0">Open a conversation:</strong></p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.openConversation('1234567890', (error) =&gt; {
  if (error) {
    // Handle the error
  } else {
    // The conversation has been opened
  }
});
</code></pre>
<p sandboxuid="0"><strong sandboxuid="0">Open a share dialog:</strong></p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.openShareDialog(
  'Share this awesome content!',
  'This is some great content that you should check out.'
);
</code></pre>
<p sandboxuid="0"><strong sandboxuid="0">Open a URL in the system browser:</strong></p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.openUrlInSystemBrowser('https://minepi.com');
</code></pre>
<p sandboxuid="0"><strong sandboxuid="0">Request a permission:</strong></p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.requestPermission('storage', (hasPermission) =&gt; {
  if (hasPermission) {
    // The permission has been granted
  } else {
    // The permission has been denied
  }
});
</code></pre>
<p sandboxuid="0"><strong sandboxuid="0">Scan a QR code:</strong></p>
<pre sandboxuid="0"><code class="language-javascript" sandboxuid="0">Pi.scanQrCode((error, result) =&gt; {
  if (error) {
    // Handle the error
  } else {
    // The QR code has been scanned
  }
});
</code></pre>
</span>