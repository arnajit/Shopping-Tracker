# Shopping Cart Tracker (GitHub Pages + Google Sheets)

A phone-friendly web app for tracking what you put in your cart at Reliance (or any store).
It works out each line total from the price and quantity, including kg/g and L/ml conversions,
shows MRP vs offer price and how much you save, and saves every item to a Google Sheet.

**Files**
- `index.html` is the web app. It goes on GitHub.
- `Code.gs` connects the app to your Google Sheet. It goes into Apps Script, **not** GitHub.

---

## Step 1: Create the Google Sheet and backend (5 min)

1. Go to https://sheets.new and create a new sheet. Name it something like **Shopping Tracker**.
2. In the sheet, open **Extensions → Apps Script**.
3. Delete the code that's already there and paste in the full contents of `Code.gs`.
4. On line 10, set your own passcode (a 4–6 digit number is easiest to type in the store):
   `const PASSCODE = '1234';` → for example `const PASSCODE = '58291';`
5. Click **Save** (💾).
6. Choose **setup** from the function dropdown at the top, then click **Run**.
   - Google will ask for permission. Click **Review permissions**, choose your account,
     then **Advanced → Go to (project name) (unsafe)**, then **Allow**.
     (The warning appears because this is your own unpublished script.)
   - This adds a **Cart** tab and a **Trips Summary** tab to your sheet.
7. Click **Deploy → New deployment**.
   - Click the ⚙ next to "Select type" and choose **Web app**.
   - **Execute as:** Me
   - **Who has access:** **Anyone** (required so your phone can reach it; your passcode protects it)
   - Click **Deploy** and copy the **Web app URL**. It ends in `/exec`.

## Step 2: Put the app on GitHub Pages (5 min)

0. *(Recommended)* Open `index.html` in any text editor, find `const SCRIPT_URL = '';`
   and paste your Web App URL between the quotes:
   `const SCRIPT_URL = 'https://script.google.com/macros/s/…/exec';`
   Then any phone that opens the app only has to enter the passcode.
1. Sign in at https://github.com and click **New repository**.
   Name it e.g. `shopping-tracker`, set it to **Public**, and click **Create repository**.
2. Click **uploading an existing file**, drag in `index.html`, and click **Commit changes**.
3. Go to the repo's **Settings → Pages**.
   Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, then **Save**.
4. Wait 1–2 minutes and refresh. Your app link appears at the top, e.g.
   `https://YOUR-USERNAME.github.io/shopping-tracker/`

> Your **passcode is never stored on GitHub**. It lives only in Code.gs (private to your Google account)
> and on your phone after you unlock. The Sheet link on its own is useless without the passcode,
> and after 10 wrong guesses the sheet blocks all requests for 15 minutes.

## Step 3: Open the app and unlock it

1. Open your GitHub Pages link on your phone.
2. If you pasted the link in Step 2.0, you'll see the **🔒 Enter passcode** screen right away.
   Otherwise, Settings opens first: paste the Web App URL, tap **Save**, and the passcode screen appears.
3. Type your passcode and tap **Unlock**. The phone remembers it, so you won't be asked again.
4. Optional: in your phone's browser menu, tap **Add to Home screen** to use it like an app.

**Lock again / sign out:** ⚙ Settings → **🔒 Lock app**.
**Change your passcode:** edit `PASSCODE` in Code.gs, then redeploy (see "Changing the backend later").
Every phone will be asked for the new passcode on its next save.

---

## How to use it in the store

| Field | What to enter | Example |
|---|---|---|
| Item name | Anything | Tomato |
| MRP | Printed MRP | 60 |
| Offer price | Shelf/offer price (leave blank if same as MRP) | 48 |
| This price is for | Quantity and unit the price is for | 1 kg |
| I'm buying | How much you're putting in the cart | 750 g |

The line total (₹36 here) and savings (₹9) appear before you add the item.

- **+ / −** change the quantity, in steps that suit the unit: 50 g, 0.25 kg, 100 ml, 0.5 L, 1 pc. You can also type a quantity directly. Totals update right away.
- **Edit** loads the item back into the form. **Delete** removes it from the app and the sheet.
- The bar at the bottom shows **Total to pay**. Check it against the bill at the counter.
- A small orange dot next to an item means it hasn't reached the sheet yet (e.g. weak signal in the store).
  It retries automatically. Tap the status text at the bottom to retry now.
- **Finish trip ✓** marks everything as *Bought* in the sheet and starts a fresh cart.
- Tap the **trip name** at the top to start a new trip or open an earlier one.

**Units supported:** g, kg, ml, L, pc, dozen, pack.
The app converts between units of the same kind (e.g. price per kg while buying in g, or price per dozen while buying pieces).

## What the Google Sheet looks like

**Cart** tab: one row per item:
`ID | Trip | Added On | Item | MRP | Offer Price | Price For | Price Unit | Qty | Qty Unit | Line Total | MRP Total | Savings | Status | Updated On`

**Trips Summary** tab: totals per trip (items, MRP value, amount paid, amount saved), updated automatically.

Change quantities in the **app** rather than directly in the sheet. Totals are worked out when the app saves an item.

---

## Changing the backend later

If you edit `Code.gs`, go to **Deploy → Manage deployments → ✏️ Edit**, set Version to **New version**, and click **Deploy**.
This keeps the same URL. (Creating a *new* deployment gives you a new URL, which you'd then need to paste into Settings again.)

## Troubleshooting

| Problem | Fix |
|---|---|
| "Wrong passcode" | Must exactly match `PASSCODE` in Code.gs. If you changed it, did you redeploy with **New version**? |
| "Too many wrong passcodes" | 10 wrong tries in a row. Wait 15 minutes. |
| "Unexpected reply…" | The URL must end in `/exec`, not `/dev`, and access must be **Anyone**. |
| Test fails with a network error | Make sure you deployed as a **Web app**, and redeploy with **New version** after any code change. |
| GitHub page shows 404 | Wait 2 minutes after enabling Pages, and check the file is named exactly `index.html`. |
| Items stay with an orange dot | Weak signal. They save automatically once you're back online, or tap the status line to retry. |
