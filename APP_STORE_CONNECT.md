# App Store Connect — Copy & Submission Guide

## Identifiers (do not change after first upload!)
- **Bundle ID:** `com.snipsafe.app`
- **In-App Purchase Product ID (Non-Consumable):** `com.snipsafe.app.pro`
- **Price (App):** Free (`0 kr` / `$0.00`)
- **Price (Pro IAP):** Suggested launch price `49 kr` / `$4.99` (later `79–99 kr` / `$7.99–$9.99`)
- **Primary Category:** Productivity
- **Secondary Category:** Utilities (or Developer Tools)
- **App Privacy:** Data Not Collected
- **Encryption:** `ITSAppUsesNonExemptEncryption = NO` (already set in `Info.plist`)

---

## English (Primary — U.S. / International)

- **Name (30 chars max):** `SnipSafe — Screenshot & OCR` *(27 chars)*
- **Subtitle (30 chars max):** `100% Local, Auto-Redact & Pin` *(29 chars)*
- **Keywords (100 chars max):** `screenshot,snip,capture,ocr,qr,blur,redact,annotate,pin,privacy,local,screen,frame,ruler,color` *(94 chars)*
- **Promotional Text:**
  > Fast, 100% local macOS screenshots with smart auto-redaction, on-device OCR & QR, studio frames, and floating pinned clips — zero cloud uploads, no subscriptions.

### Description (English)
```
SnipSafe is a fast, native macOS menu bar screenshot tool built for speed and privacy. Every capture, annotation, OCR scan, and redaction happens 100% locally on your Mac — zero cloud uploads, no accounts, and no subscriptions.

FREE FEATURES
• Instant area capture, one-click Window Snap (Space), and 3-second delayed capture
• Copy to clipboard, Save as PNG/JPG (with optional Quick Save folder), Share via AirDrop/Mail/Messages
• Floating Pinned Clips: keep reference screenshots above other windows, scroll to zoom, toggle translucency, or Option+Drag straight into Slack, Mail, or Figma
• Clean annotation tools: Crop & Select, Arrow, Rectangle, Ellipse, Line, Pen, Highlighter, Text, Numbered Steps, Pixelate Blur, and Solid Mask
• Full undo/redo history and live editing of existing annotations

SNIPSAFE PRO (ONE-TIME PURCHASE — NO SUBSCRIPTION)
• Smart Auto-Redaction (⌘R): automatically finds and blurs emails, phone numbers, credit cards, national IDs, IBANs, IP addresses, and API keys locally on-device
• Studio Frames (⌘B): 8 Nordic gradient backdrops, padding presets, corner radius, and aspect ratios (Auto, 16:9, 4:3, 1:1)
• On-Device OCR & QR Scanning (⌘O / Direct OCR): extract text and decode QR codes offline in any language
• Spotlight Focus, Pixel Ruler, and HEX Color Picker (C)
• Persistent local clip history across restarts + edit images from clipboard or disk

Built natively in Swift for Apple Silicon & Intel (macOS 14+).
```

---

## Svenska (Swedish Localization)

- **Name (30 chars max):** `Skärmklipp — Foto, OCR & Sudd` *(29 chars)*
- **Subtitle (30 chars max):** `100 % lokal, Auto-sudd & Fäst` *(29 chars)*
- **Keywords (100 chars max):** `skärmklipp,skärmdump,skärmbild,ocr,qr,sudda,rita,fäst,integritet,lokal,klipp,ram,färg,linjal` *(92 chars)*
- **Promotional Text:**
  > Snabba, 100 % lokala skärmklipp för Mac med smart auto-sudd, lokal OCR/QR, studioramar och fästa klipp — ingen molnuppladdning och ingen prenumeration.

### Description (Svenska)
```
Skärmklipp är ett snabbt och stilrent menyradsverktyg för macOS byggt för fart och integritet. Varje skärmklipp, ritning, OCR-skanning och suddning sker 100 % lokalt på din Mac — ingen molnuppladdning, inget konto och ingen prenumeration.

GRATISFUNKTIONER
• Snabba områdesklipp, fönsterklipp med ett klick (Mellanslag) och 3 sekunders fördröjning
• Kopiera till urklipp, spara som PNG/JPG (med valfri snabbspara-mapp) eller dela via AirDrop, Mail och Meddelanden
• Fästa klipp: håll skärmklipp svävande ovanpå andra fönster, skrolla för zoom, växla genomskinlighet eller ⌥+Dra direkt in i Slack, Mail eller Figma
• Kompletta ritverktyg: Beskär & markera, Pil, Ram, Cirkel, Linje, Penna, Markör, Text, Stegnummer, Sudda och Täck
• Full ångra/gör om-historik och live-redigering av befintliga ritningar

SKÄRMKLIPP PRO (ENGÅNGSKÖP — INGEN PRENUMERATION)
• Smart Auto-sudda (⌘R): hittar och suddar automatiskt e-post, telefonnummer, kortnummer, personnummer, IBAN, IP-adresser och API-nycklar lokalt på enheten
• Studioramar (⌘B): 8 nordiska gradientbakgrunder, marginaler, hörnradie och bildformat (Auto, 16:9, 4:3, 1:1)
• Lokal OCR & QR-skanning (⌘O / Direkt-OCR): kopiera text och läs QR-koder helt offline på alla språk
• Fokusverktyg (Spotlight), Pixellinjal (Mät) och HEX-pipett (C)
• Sparad klipphistorik mellan omstarter samt redigering av bilder från urklipp eller fil

Byggd nativt i Swift för Apple Silicon & Intel (macOS 14+).
```

---

## App Review Notes (Paste into App Store Connect)
```
SnipSafe (Swedish: Skärmklipp) is a macOS menu bar utility (viewfinder icon in the top menu bar).

1. Screen Recording Permission: Used strictly locally via Apple's ScreenCaptureKit to capture user-selected screen regions/windows and run on-device Apple Vision OCR and Auto-Redaction. No images or data ever leave the user's Mac.
2. Global Shortcuts: Implemented using Carbon RegisterEventHotKey inside the App Sandbox — no Accessibility permission is required.
3. In-App Purchase: One-time Non-Consumable Pro unlock (`com.snipsafe.app.pro`) via StoreKit 2, accessible from the menu bar ("Unlock SnipSafe Pro…"), Settings, or by clicking any Pro-badged feature (Auto-Redact, Studio Frame, OCR, Spotlight, Ruler, Eyedropper). Restore Purchase is included in the Pro window.
```

---

## Hosting the Support & Privacy Pages (Free in 2 minutes)
The `docs/` folder contains ready-to-deploy static pages:
- `docs/index.html` → `https://snipsafe.app/`
- `docs/support/index.html` → `https://snipsafe.app/support`
- `docs/privacy/index.html` → `https://snipsafe.app/privacy`

You can host `docs/` for free on **Cloudflare Pages** or **GitHub Pages**. If you use a different domain (e.g., `https://snipsafe.pages.dev`), just update the 3 URLs in `Skarmklipp/App/Localization.swift` and the contact email in `docs/support/index.html` & `docs/privacy/index.html`.
