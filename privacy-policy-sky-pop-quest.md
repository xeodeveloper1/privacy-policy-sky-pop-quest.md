<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Privacy Policy — Sky Pop Quest</title>
  <style>
    :root {
      --sky-top: #3cacee;
      --sky-bottom: #eaf7ff;
      --card-bg: #fffdf7;
      --border: #f0d7a0;
      --accent: #f4a300;
      --accent-dark: #8c5308;
      --text: #3b2a1a;
      --muted: #6c5b4b;
      --link: #1565c0;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      color: var(--text);
      line-height: 1.65;
      background: linear-gradient(180deg, var(--sky-top) 0%, #9ad9fa 35%, var(--sky-bottom) 100%);
      min-height: 100vh;
      padding: 24px 16px 48px;
    }

    .container {
      max-width: 820px;
      margin: 0 auto;
    }

    .hero {
      text-align: center;
      color: #ffffff;
      margin-bottom: 24px;
      text-shadow: 0 2px 6px rgba(21, 70, 110, 0.35);
    }

    .hero h1 {
      margin: 0 0 6px;
      font-size: clamp(1.85rem, 4vw, 2.6rem);
      font-weight: 800;
      letter-spacing: 0.02em;
    }

    .hero p {
      margin: 0;
      font-size: 1rem;
      font-weight: 600;
      opacity: 0.96;
    }

    .card {
      background: var(--card-bg);
      border: 3px solid var(--border);
      border-radius: 22px;
      padding: 28px 24px;
      box-shadow: 0 10px 28px rgba(20, 74, 118, 0.14);
    }

    .meta-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px 20px;
      padding: 12px 16px;
      margin-bottom: 24px;
      background: #fff4d6;
      border: 1.5px solid #f0d7a0;
      border-radius: 14px;
      font-size: 0.92rem;
      color: var(--accent-dark);
    }

    h2 {
      margin: 26px 0 10px;
      padding-bottom: 6px;
      font-size: 1.25rem;
      color: var(--accent-dark);
      border-bottom: 2px solid #f5e5be;
    }

    h2:first-of-type {
      margin-top: 8px;
    }

    p {
      margin: 0 0 12px;
    }

    ul {
      margin: 0 0 14px;
      padding-left: 22px;
    }

    li {
      margin-bottom: 6px;
    }

    a {
      color: var(--link);
      font-weight: 600;
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    .note-box {
      margin: 14px 0;
      padding: 14px 16px;
      background: #eef8ff;
      border-left: 4px solid var(--sky-top);
      border-radius: 10px;
      font-size: 0.95rem;
    }

    .contact-box {
      margin-top: 12px;
      padding: 16px;
      background: #fff8e6;
      border: 1.5px solid var(--border);
      border-radius: 14px;
    }

    footer {
      margin-top: 24px;
      text-align: center;
      font-size: 0.88rem;
      color: var(--muted);
    }

    @media (max-width: 600px) {
      .card {
        padding: 20px 16px;
        border-radius: 18px;
      }
    }

    @media print {
      body {
        background: #ffffff;
        padding: 0;
      }
      .hero {
        color: var(--accent-dark);
        text-shadow: none;
      }
      .card {
        box-shadow: none;
        border: none;
        padding: 0;
      }
    }
  </style>
</head>
<body>
  <main class="container">
    <header class="hero">
      <h1>Sky Pop Quest</h1>
      <p>Privacy Policy</p>
    </header>

    <article class="card">
      <div class="meta-bar">
        <span><strong>Effective Date:</strong> December 24, 2026</span>
        <span><strong>App Package:</strong> com.aistudio.skypopgems.vqtrmb</span>
        <span><strong>Developer Contact:</strong> <a href="mailto:xeo.developer1@gmail.com">xeo.developer1@gmail.com</a></span>
      </div>

      <p>
        This Privacy Policy explains how <strong>Sky Pop Quest</strong> ("we," "our," or "the App") handles
        information when you install and play the game on Android devices. Your privacy matters to us, and we
        designed Sky Pop Quest to work primarily offline without requiring user accounts or collecting personal
        contact information.
      </p>

      <h2>1. Information We Do Not Collect Directly</h2>
      <p>
        We do <strong>not</strong> operate user accounts, cloud profiles, or login systems, and we do
        <strong>not</strong> directly collect, ask for, or store personally identifiable information such as:
      </p>
      <ul>
        <li>Your name, email address, phone number, or physical address</li>
        <li>Contacts, photos, videos, audio recordings, or files on your device</li>
        <li>Precise GPS location, camera access, or microphone access</li>
        <li>Payment card or financial account details</li>
      </ul>

      <h2>2. Local On-Device Storage</h2>
      <p>
        Sky Pop Quest saves your gameplay data strictly on your device using Android
        <strong>SharedPreferences</strong>. This locally stored data includes:
      </p>
      <ul>
        <li>Current level, highest unlocked level, high scores, and stars earned per level</li>
        <li>Remaining booster counts (Popper, Hammer, and Rainbow)</li>
        <li>Audio preferences (Sound Effects ON/OFF and Background Music ON/OFF)</li>
        <li>Whether you have already seen the initial tap-to-pop tutorial hint</li>
      </ul>
      <div class="note-box">
        <strong>Android Backup:</strong> Depending on your device settings, Android's built-in Auto Backup
        feature may back up this local app preference data to your personal Google account so your progress
        can be restored if you reinstall the app or switch devices. We do not receive or access those backups.
      </div>

      <h2>3. Advertising &amp; Third-Party Services (Google AdMob)</h2>
      <p>
        To keep Sky Pop Quest free to play, the App integrates <strong>Google AdMob</strong>
        (Google Mobile Ads SDK) to display:
      </p>
      <ul>
        <li><strong>Interstitial Ads:</strong> Occasional full-screen ads shown after completing levels (with cooldown gating).</li>
        <li><strong>Rewarded Ads:</strong> Optional video ads you can choose to watch to refill boosters when their count reaches zero.</li>
      </ul>
      <p>
        When loading or showing ads, Google AdMob may automatically collect and process certain device and
        usage information in accordance with Google's privacy policies, including:
      </p>
      <ul>
        <li>Advertising ID (such as Google Advertising ID) and other app-set/device identifiers</li>
        <li>IP address and coarse (non-precise) location derived from IP address</li>
        <li>Device model, operating system version, language, and network status</li>
        <li>Ad impression, click, performance, and basic diagnostic/crash telemetry</li>
      </ul>
      <p>
        This data is used by Google for ad delivery, frequency capping, fraud prevention, analytics, and
        (where permitted by your device settings and applicable law) ad personalization. Sky Pop Quest works
        offline when no internet connection is available, and gameplay progression is never blocked if an ad
        fails to load.
      </p>
      <ul>
        <li><a href="https://policies.google.com/privacy" target="_blank" rel="noopener noreferrer">Google Privacy Policy</a></li>
        <li><a href="https://policies.google.com/technologies/ads" target="_blank" rel="noopener noreferrer">How Google Uses Data in Advertising</a></li>
        <li><a href="https://support.google.com/googleplay/android-developer/answer/6048248" target="_blank" rel="noopener noreferrer">Google Play Advertising ID Info</a></li>
      </ul>

      <h2>4. App Permissions</h2>
      <p>Sky Pop Quest requests only the minimum permissions necessary to function:</p>
      <ul>
        <li><code>INTERNET</code> — Used by Google AdMob to load and display advertisements.</li>
        <li><code>ACCESS_NETWORK_STATE</code> — Used to check whether the device is online before attempting to preload ads, preventing unnecessary errors offline.</li>
      </ul>
      <p>
        The App does <strong>not</strong> request dangerous runtime permissions such as Location, Camera,
        Microphone, Contacts, Phone, or broad Storage/Media permissions.
      </p>

      <h2>5. Children's Privacy</h2>
      <p>
        We do not knowingly collect personal information directly from children under the age of 13 (or the
        applicable minimum age in your country). Third-party advertising SDKs used in the App are governed by
        Google's policies and applicable child-protection laws. If you are a parent or guardian and believe a
        child has provided personal information or have questions about ad settings, please contact us at the
        email below.
      </p>

      <h2>6. Data Retention, Deletion &amp; Your Choices</h2>
      <ul>
        <li>
          <strong>Delete Local Game Data:</strong> You can erase all locally saved scores, levels, boosters,
          and preferences at any time by clearing Sky Pop Quest's app data in Android Settings
          (<em>Settings → Apps → Sky Pop Quest → Storage → Clear data</em>) or by uninstalling the App.
        </li>
        <li>
          <strong>Manage Ad Preferences:</strong> You can reset or delete your Android Advertising ID and opt
          out of personalized ads via <em>Settings → Google → Ads</em> (or <em>Settings → Privacy → Ads</em>,
          depending on your Android version).
        </li>
        <li>
          <strong>Privacy Rights (GDPR / UK GDPR / CCPA):</strong> Because we do not collect or store your
          personal data on our own servers, you may manage ad-related data rights through Google's privacy
          controls linked above or contact us with any request or question.
        </li>
      </ul>

      <h2>7. Security</h2>
      <p>
        Local game saves stay inside Android's sandboxed app storage, and all network communication initiated
        by Google AdMob uses encrypted HTTPS connections. While no digital transmission or storage method is
        100% immune to risk, we minimize exposure by avoiding custom servers and limiting permissions.
      </p>

      <h2>8. Changes to This Privacy Policy</h2>
      <p>
        We may update this Privacy Policy from time to time to reflect app updates, new features (such as
        updated ad settings or store compliance requirements), or legal changes. Any updates will be posted on
        this page with a revised Effective Date.
      </p>

      <h2>9. Contact Us</h2>
      <div class="contact-box">
        <p style="margin: 0;">
          If you have any questions or concerns about this Privacy Policy or <strong>Sky Pop Quest</strong>,
          please contact the developer at:<br>
          <strong>Email:</strong> <a href="mailto:xeo.developer1@gmail.com">xeo.developer1@gmail.com</a>
        </p>
      </div>
    </article>

    <footer>
      &copy; 2026 Sky Pop Quest. All rights reserved.
    </footer>
  </main>
</body>
</html>
