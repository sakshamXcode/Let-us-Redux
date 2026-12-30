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

## How it works

Every change takes the same road.

<a href=".github/flow.svg"><picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Let us Redux works: Deposit 100 €, then Not dollars, then Reducer, then Store, then New balance"></picture></a>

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
