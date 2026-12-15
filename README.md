# Poker Settle-Up

A single-file calculator that tells your poker group **who pays whom** at the end of the night. No chip types to track and nothing to install. Just set the buy-in, enter each player's buy-ins and final stack, and read off the payments.

**Live site:** `https://adityasambar.github.io/Poker-Settler/`

---

## How to use it

### Step 1: Set up one buy-in

Do this once at the start of the game.

```
┌─ One buy-in ──────────────────────────────┐
│  Chips you get   Money it costs   Symbol  │
│  [ 200        ]  [ 100         ]  [ ₹ ]   │
│                                           │
│  1 chip = ₹0.5 · each buy-in = 200 chips  │
│  for ₹100                                 │
└───────────────────────────────────────────┘
```

- **Chips you get:** how many chips one buy-in gives a player.
- **Money it costs:** what that buy-in costs in real money.
- **Symbol:** the currency symbol (default ₹).

The line underneath confirms the chip value, so you can check you typed it right.

### Step 2: Add players

Tap **Add player** for each person at the table. Give them a name and set their number of buy-ins using **−** and **+**. Rebuys count, so a player who bought in twice has **2**.

```
┌─ Player ───────────────────────────────┐
│  [ Aditya                         ] [✕]│
│                                        │
│  Buy-ins              Final stack      │
│  [−] [ 2 ] [+]        [ 700        ]   │
│                                        │
│  Bought in: 400 chips                  │
│                      Net +300 (+₹150)  │
└────────────────────────────────────────┘
```

### Step 3: Enter final stacks at the end

When the game ends, each player counts their chips and you type that number into **Final stack (chips)**. Their net profit or loss appears straight away, green for a win and red for a loss.

### Step 4: Read the payments

```
┌─ Who pays whom ───────────────────┐
│  Rahul pays Aditya        ₹75     │
│  Karan pays Aditya        ₹50     │
│  Meera pays Aditya        ₹25     │
│                                   │
│  [Copy payments] [Reset everything]│
└───────────────────────────────────┘
```

Tap **Copy payments** to paste the list into your group chat.

---

## Worked example

Buy-in: **200 chips = ₹100** (so 1 chip = ₹0.50)

| Player | Buy-ins | Chips bought | Final stack | Net chips | Net money |
|--------|--------:|-------------:|------------:|----------:|----------:|
| Aditya | 2       | 400          | 700         | +300      | **+₹150** |
| Rahul  | 1       | 200          | 50          | −150      | **−₹75**  |
| Meera  | 1       | 200          | 150         | −50       | **−₹25**  |
| Karan  | 1       | 200          | 100         | −100      | **−₹50**  |

The chips balance: 1000 bought in and 1000 at the end. The calculator then gives:

- Rahul pays Aditya ₹75
- Karan pays Aditya ₹50
- Meera pays Aditya ₹25

---

## The warning box

If the final stacks don't add up to the total chips bought in, a red box appears:

```
┌──────────────────────────────────────────────────┐
│ Final stacks total 950 chips but buy-ins total   │
│ 1,000 (−50 chips off). Recheck counts.           │
└──────────────────────────────────────────────────┘
```

This usually means a stack was miscounted or a rebuy wasn't entered. When the chips balance, you see a quiet grey "Chips balance" line instead.

---

## How the settlement works

1. **Net per player:** final stack minus chips bought in, converted to money.
2. **Exact matches first:** if a loser owes exactly what a winner is owed, they are paired with a single payment.
3. **Largest against largest:** the biggest debtor pays the biggest creditor as much as they can, and this repeats until everyone is settled.

This is the same net-balance idea behind Splitwise's "simplify debts". It is always correct and uses very few payments. It isn't guaranteed to be the absolute minimum, because that is a hard problem, but for a poker table it almost always is.

---

## Good to know

- **Your data is saved in your browser.** Refreshing the page won't lose a game in progress, but it stays on that device only.
- **Reset everything** clears all players and settings.
- **Works on phones.** The layout is built for mobile, and light and dark mode follow your device.
- Everything lives in `index.html`. There are no other files, libraries or servers.

## Deploying on GitHub Pages

1. Put `index.html` (and this README) in the root of your repo.
2. Go to **Settings → Pages**.
3. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
4. Wait a minute or two, then open your site's link.
