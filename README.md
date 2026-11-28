# CGS-client

The storefront, the player and the upload flow for **Cosmic Game Sanctuary** —
an indie game store where an agent can buy on your behalf, revenue splits pay a
whole team atomically, and trials are metered by the minute.

Three repos, not a monorepo: **client** (here — the storefront, player and
upload flow), [**CGS-docs**](https://github.com/cosmic-game-sanctuary/CGS-docs)
(the pitch, the architecture writeup, the API contract), and
[**CGS-server**](https://github.com/cosmic-game-sanctuary/CGS-server) (the API,
chain integration, the agent).

**[Full demo](https://youtu.be/WyJehf7Vgb4)** · [How it all works](https://github.com/cosmic-game-sanctuary/CGS-docs/blob/main/ARCHITECTURE.md) · [API contract](https://github.com/cosmic-game-sanctuary/CGS-docs/blob/main/INTEGRATION.md) · [Submission](https://ethglobal.com/showcase/cosmicgamesanctuary-da0gn)

Built for ETHOnline 2026. React 19 + Vite + Tailwind v4.

![The catalog: "The money goes where you think it goes."](docs/screenshots/catalog.webp)

![Deadzone running in the page on a paid trial, with the meter in the corner](docs/screenshots/play.webp)

<p align="center"><i>A Godot game running in the tab on a paid trial. The meter buys each next minute from the player's own wallet as they play.</i></p>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/listing.webp" alt="A game listing with its buy box, trial credit and revenue split"></td>
    <td width="50%"><img src="docs/screenshots/checkout.webp" alt="Checkout at its pay step, with trial credit taken off the price"></td>
  </tr>
  <tr>
    <td><b>A listing.</b> Buy it, or try it by the minute first. The split shows exactly who gets paid, and is locked at publish.</td>
    <td><b>Checkout is an overlay, not a page.</b> What you already spent trying the game comes off the price. One press signs and pays.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/money.webp" alt="The My money page with earnings, wallet, claimable shares and per-game totals"></td>
    <td width="50%"><img src="docs/screenshots/agent.webp" alt="The agent setup page"></td>
  </tr>
  <tr>
    <td><b>Your money.</b> Earnings across every team, each game's share waiting in its own split contract, and a claim we pay the gas for.</td>
    <td><b>Your agent.</b> Give it a budget and a list of wants. It waits for the last hour of a sale and decides what the money is best spent on.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/publish.webp" alt="The first step of the publish flow, a dropzone for a build"></td>
    <td width="50%"><img src="docs/screenshots/manage.webp" alt="The manage screen for a published game"></td>
  </tr>
  <tr>
    <td><b>Publish.</b> Drop a zip and it runs right there, before you commit to anything. Then details, splits, and publish.</td>
    <td><b>Manage a game.</b> Sales, earnings, owners and plays at a glance, then the listing, sales and trial settings below.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/studio.webp" alt="A studio page with its games, ENS name, credits and team"></td>
    <td width="50%"><img src="docs/screenshots/why.webp" alt="The Why we built this modal"></td>
  </tr>
  <tr>
    <td><b>A studio.</b> Its ENS name, its games, and credits derived from the splits on everything it published.</td>
    <td><b>Why we built this.</b> The censorship story lives here, off the shopfront.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/menu.webp" alt="The profile menu open, with balance and wallet address"></td>
    <td width="50%"><img src="docs/screenshots/notifications.webp" alt="The notifications panel"></td>
  </tr>
  <tr>
    <td><b>Everything about you, behind one control.</b> Balance, your wallet address for adding funds, and the pages that are yours.</td>
    <td><b>Notifications.</b> A panel, not a page. Sales of your games, invites, and what your agent did.</td>
  </tr>
</table>

---

## What's built

Real, tested end to end against the live API on Arc testnet (Circle's EVM
chain, where USDC is the gas token), Sepolia for ENS, and Groq. Nothing below
is a mock.

**Buy and play.** Browse with no login, sign in with just an email, buy, and
the game boots in the same tab a few seconds later. The build is pinned to
IPFS and unpacked live in the browser, no gateway, no install.

**Try before you buy.** Play a game by the minute, metered automatically from
your own wallet over x402 and settled through Circle Gateway, so a one-cent
minute never pays its own network fee. Every cent already spent trying it
comes off the price if you buy.

**Publish and split.** Drop a zip and watch it run before it's even
published. Split revenue with a team by email — a teammate who has never
touched a wallet is on the credits and gets paid the moment they accept, and
the split locks at publish with no edit affordance anywhere in the app.

**The agent.** Set a want and a ceiling on a game's own listing, fund its
wallet, and walk away. `/agent` shows its balance, every want, and a full
decision feed. Its identity is an ERC-8004 registration, it reads the
public `GameRegistry` events on Arc, decides at the last
responsible moment before a sale ends, and calls a model only when the
choice is genuinely contested.

**Everything about you, behind the profile menu.** `/library` (keys you
hold, plus what you're waiting on), `/money` (what you earned, what's still
owed, and a withdrawal signed in the tab), your studio page (team, ENS name,
credits). Three pages, one action, the wallet inline — no settings page,
because there's nothing else to configure.

Plus the ordinary storefront underneath: verified-purchase reviews with
developer replies, public profiles, sales with a checkable countdown,
moderation, and a notification panel wired to real events, not a route.

---

## Run it

```bash
npm install
cp .env.example .env.local
npm run dev
```

Two values in `.env.local` matter: `VITE_API_URL` (defaults to
`http://localhost:3000`) and `VITE_PRIVY_APP_ID`, which **must be the same
Privy app the server verifies tokens against** or every authenticated request
401s. Missing it shows a setup screen rather than failing obscurely.
`VITE_ARC_NETWORK` is `testnet` unless set, and must match the server's
`ARC_NETWORK` for a mainnet build.

Needs [CGS-server](https://github.com/cosmic-game-sanctuary/CGS-server) running
for anything past browsing.

| | |
|---|---|
| `npm run dev` | dev server |
| `npm run build` | typecheck + production build |
| `npm run lint` | eslint |
| `npm run icons` | re-extract Freehand icons after editing `WANTED` |

## Two things worth knowing before reading the code

**Uploaded games run on a second origin.** A dropped zip is unpacked in the
browser with `fflate`, written into the Cache API on a *different* origin, and
served back by a service worker there. The game frame needs `allow-same-origin`
or every engine that touches `localStorage` dies on boot — and giving that to a
stranger's build on our own origin would let it read the session. Its own
origin is same-origin with itself and cross-origin with us, which is the
property we actually wanted. Same shape as itch.io's `html-classic.itch.zone`.

In dev this needs no configuration: `localhost`, `127.0.0.1` and `[::1]` are
three origins on one machine, and the app probes for whichever the dev server
answers on. In production set `VITE_PREVIEW_ORIGIN` to a subdomain serving the
same `dist/`.

**The buyer signs their own purchases.** The server builds an EIP-3009
transfer authorization; this app signs it as EIP-712 typed data with the
buyer's own Privy wallet and hands it back, and Circle's facilitator settles it
on Arc and pays the gas. The server never holds a buyer's key, nobody is asked
to delegate their wallet to a shop, and a wallet holding exactly the price can
buy. See `src/auth/useWalletSigner.ts`.

## Layout

```
src/api/        one module per area over lib/api.ts.
                wire.ts = what the server sends, mocks/types.ts = what
                components are written against, adapt.ts knows both
src/auth/       session, Privy provider, the wallet signer
src/components/ checkout/ play/ publish/ listing/ manage/ studio/ agent/ ui/
src/routes/     one per screen
src/lib/        formatting, countdowns, and the zip-to-running-game pipeline
src/styles/     tokens.css is the whole design system
public/         preview-host.html + preview-sw.js run on the build origin
```

## Design

[DESIGN.md](DESIGN.md) is the spec, not a suggestion. The short version is
**Paper Arcade**: ink on warm paper, hard offset shadows, hand-drawn icons, and
colour rationed to money, ownership, the agent and warnings.

Two rules that get broken most often: no em dashes in any user-visible string,
and the chrome never competes with cover art.
