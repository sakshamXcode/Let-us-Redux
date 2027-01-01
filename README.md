<img src=".github/banner.webp" alt="Let us Redux: a small bank that teaches Redux" width="100%">

# Let us Redux

**A tiny bank that shows how Redux works.** Open an account, deposit in another currency, take a loan, pay it back, and watch the state change.

## Why it is useful

The same store is kept in three versions, so you can read how Redux grew up:

| File | What it shows |
|---|---|
| [`src/store-v1.js`](src/store-v1.js) | Plain Redux: one file, reducers and actions written by hand |
| [`src/store-v2.js`](src/store-v2.js) | Reducers split by feature, with thunk for async work |
| [`src/store.js`](src/store.js) | Redux Toolkit, the way it is done today |

Deposits in euros or pounds are converted with live rates from a free exchange-rate API. That is the async example.

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Let us Redux. What: A tiny bank in Redux: open an account, deposit, ask for a loan, pay in euros. Why: In a big app everybody can change everything. Redux leaves one door open, and this shows how. How: 1. Open an account. A name and an ID. They go into one store, not into the page. 2. Deposit 100 euros. The bank counts in dollars, so a thunk asks a server for today’s rate first. 3. One reducer changes the money. Only one place may touch the balance. Everything that shows it is drawn again."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. Somebody who starts with Redux and wants the smallest example that still does something. A developer who needs to see where a request belongs in Redux. A teacher who wants to show one change from click to screen."></picture>

## How it works

Every change takes the same road.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Let us Redux works: Deposit 100 €, then Not dollars, then Reducer, then Store, then New balance. One example, Deposit 100 euros: 1. Sam types 100 and picks EUR. 2. The bank counts in dollars. A thunk asks for today’s rate. 3. 100 € become $108.40, and the reducer adds it. 4. The store keeps the new balance. 5. $108.40 shows up in the corner. Nothing else is drawn again."></picture>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Deposit 100 €.** A click on a button. <sub>you</sub> [`AccountOperations.js`](src/features/accounts/AccountOperations.js)
2. **Not dollars?** A thunk asks for today’s rate. <sub>Thunk</sub> [`accountSlice.js`](src/features/accounts/accountSlice.js)
3. **Reducer.** The only place that may change money. <sub>server</sub> [`accountSlice.js`](src/features/accounts/accountSlice.js)
4. **Store.** One for accounts and customers. <sub>data</sub> [`store.js`](src/store.js)
5. **New balance.** Only what changed is drawn again. <sub>screen</sub> [`BalanceDisplay.js`](src/features/accounts/BalanceDisplay.js) → step 1 (next click)

</details>

## Run it

```bash
git clone https://github.com/sakshamXcode/Let-us-Redux.git
cd Let-us-Redux
npm install
npm start
```

A practice project from [Jonas Schmedtmann's React course](https://www.udemy.com/course/the-ultimate-react-course/), built to learn Redux from the ground up.

---

More of my projects, and a small toy version of me that dances: **[sakshamxcode.github.io](https://sakshamxcode.github.io)**
