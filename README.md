# Aegis — iOS app (Capacitor + Codemagic)

This wraps the Aegis mobile demo (`www/index.html` — the same file you've been
testing via GitHub Pages) in a thin native shell using
[Capacitor](https://capacitorjs.com/), so it can be built as a real `.ipa`
and shipped to TestFlight — all from the cloud, with no Mac required.

The web content itself is untouched. This project just adds the native
wrapper around it. When you want to update the app, replace `www/index.html`
with your latest build and push — Codemagic rebuilds and re-uploads
automatically.

## What's in here

- `www/index.html` — your app, copied in as-is.
- `capacitor.config.json` — app ID, name, and native settings.
- `resources/icon.png` — a placeholder app icon, upscaled from the shield
  mark already embedded in your HTML. It's soft at full size since the
  source was only 180×180 — swap in a crisp 1024×1024 PNG here whenever you
  have one, and the build will pick it up automatically.
- `codemagic.yaml` — the cloud build recipe (see below).
- `ios/` and `node_modules/` are deliberately **not** committed — Codemagic
  generates them fresh on every build.

## One-time setup

### 1. Register the App ID

In the [Apple Developer portal](https://developer.apple.com/account) ->
Certificates, IDs & Profiles -> Identifiers -> **+** -> App IDs -> App:

- Bundle ID: `au.com.ness.aegis` (explicit, not wildcard)
- Description: Aegis
- Capabilities: none needed for this demo

### 2. Create the app record in App Store Connect

In [App Store Connect](https://appstoreconnect.apple.com) -> My Apps -> **+**
-> New App:

- Platform: iOS
- Name: Aegis (or whatever you'd like testers to see)
- Bundle ID: select `au.com.ness.aegis` from the dropdown
- SKU: anything unique, e.g. `aegis-demo-001`

You don't need to fill in store listing details (screenshots, description,
etc.) — none of that is required just to use TestFlight.

### 3. Create an App Store Connect API key

This is what lets Codemagic sign and upload builds without you touching
certificates by hand. In App Store Connect -> Users and Access ->
Integrations -> App Store Connect API:

- Generate a key with the **App Manager** role
- Note the **Issuer ID** and **Key ID** shown on that page
- Download the `.p8` key file — Apple only lets you download it once, so
  keep it safe until it's uploaded to Codemagic in the next step

### 4. Push this project to GitHub

Create a new repo (e.g. `aegis-ios-app`) and push everything in this folder
to it.

### 5. Connect Codemagic

At [codemagic.io](https://codemagic.io), sign up/in with GitHub and add this
repo as a new app. When it asks what kind of project this is, choose
**Capacitor**. Codemagic can generate its own build configuration through
that wizard — if it differs from the included `codemagic.yaml`, either works;
use whichever one actually builds successfully, since Codemagic's exact
tooling shifts between releases.

Then, in Codemagic's Team settings -> Integrations -> App Store Connect, add
a new integration named **appstore** using the Issuer ID, Key ID, and `.p8`
file from step 3. This name has to match the `integrations.app_store_connect`
value in `codemagic.yaml` if you're using the included file.

### 6. Start a build

Trigger a build from the Codemagic dashboard (or just push a commit). It
will install dependencies, generate the iOS project, build, sign, and upload
to App Store Connect automatically. A first build typically takes
10–20 minutes; watch the log if anything fails; it's almost always a signing
or bundle-ID mismatch, and the log will say exactly which.

### 7. Add testers

Once the build finishes processing in App Store Connect (usually 5–30
minutes after upload — you'll get an email), go to your app -> TestFlight:

- **Internal testers**: anyone with a role on your App Store Connect team.
  Add them under "App Store Connect Users" and they get access within
  minutes, no review needed.
- **External testers**: anyone else, by email, in groups of up to 10,000.
  Requires a one-time "Beta App Review" from Apple (usually well under 48
  hours) before the first build reaches them.

Testers install the free **TestFlight** app from the App Store, accept your
invite, and install Aegis through it — full-screen, icon on their home
screen, updates whenever you ship a new build.

## Updating the app later

1. Replace `www/index.html` with your new build.
2. Commit and push.
3. Codemagic rebuilds and uploads a new build automatically; the build
   number increments on its own (see the `codemagic.yaml` step for that).
4. Existing testers get a push notification in TestFlight that an update is
   ready.

## Costs

- Apple Developer Program: US$99/year (you already have this).
- Codemagic: free tier covers ~500 build minutes/month, which is plenty for
  occasional updates to one small app.
