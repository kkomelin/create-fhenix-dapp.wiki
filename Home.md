## How to extend/develop this project

1) `git clone git@github.com:kkomelin/create-fhenix-dapp.git && cd create-fhenix-dapp && pnpm i`
2) `pnpm install --global rollup`
3) `pnpm build-and-cli:dev` - accept all default options
4) `cd my-fhenix-dapp-example`
5) `pnpm chain:start && pnpm deploy:contracts`
6) `pnpm start`
7) Open http://localhost:3000 in our browser.
8) Add the following network to the Metamask wallet:
```
Network name: Fhenix Local
New RPC URL: http://127.0.0.1:42069
Chain ID: 412346
Currency symbol: tFHE
Block explorer: http://localhost:3000/blockexplorer
```
9) Connect your metamask wallet using the button in the right-hand corner of the app.
10) Open the project in VSCode.
11) Open `./my-fhenix-dapp-example/packages/frontend/components/fhenix/CounterForm.tsx` in VSCode and make changes.
12) Test the updated version in the browser.