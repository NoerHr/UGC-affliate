# HOW TO RUN THE TOOL (MUST READ)

This tool uses **Gemini AI (BYOK / Bring Your Own Key)**.
This means: **the API key is NOT included** — buyers must use **their own API key**.


## REQUIREMENTS BEFORE RUNNING

Make sure your computer already has:

1. **Node.js**
   Download at: [https://nodejs.org](https://nodejs.org)
   (version 18 or newer recommended)

2. **Gemini API Key**
   Get one for free at Google AI Studio


## STEP 1 — EXTRACT THE FILE

1. Download the **.zip** file
2. Extract it to any folder
3. Open the extracted folder


## STEP 2 — INSTALL DEPENDENCIES

1. Open **Terminal / CMD / PowerShell**
2. Go to the project folder
3. Run this command:

```bash
npm install
```

Wait until it finishes (only needed once).



## STEP 3 — RUN THE TOOL

In the same terminal, run:

```bash
npm run dev
```
If you get an error and can't run npm run dev, try this:
## 🔑 Extra step: check vite
```bash
npm list vite
```

If the result is empty

install vite:

```bash
npm install -D vite
```

⚠️ Don't use quotation marks
⚠️ Don't share your API key with anyone
If it works, an address like this will appear:

```
http://localhost:5173 (depending on your port)
```

Open that address in your browser (Chrome recommended).


## ❗ IMPORTANT NOTES

* ❌ The tool **cannot be run by double-clicking**
* ❌ The API key is **not provided by the seller**
* ✅ Everything runs **on your own computer**
* ✅ API costs follow **your own Gemini account**


## 🧠 IF YOU GET AN ERROR

**Node not recognized**
→ Node.js is not installed yet

**API key error**
→ Check whether the file uses a Tier 1 (paid/subscription) API key or the free tier — the free tier doesn't work.

**Blank page**
→ Close the terminal → run it again


## 📜 DISCLAIMER

The source code is sold as-is.
Use of the Gemini API follows Google's policies.
The seller is not responsible for API costs or misuse by the user.
