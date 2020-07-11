# Steps
1. ✅  Get rollup to compile simple javascript
2. ✅  Get rollup to compile my custom module
3. ⬜ Get rollup to include stampit library



## 1) Compile simple javascript ([commit link](https://github.com/Marcamillian/AudioToy/commit/6a816d2b5d12d72d86225a961658c2716f7fe3dc))

- npm install rollup `npm install rollup`
- create file to compile `src/main.js`
- create `rollup.config.js`
- add npm script to call rollup

## 2) Include my module ([commit link](https://github.com/Marcamillian/AudioToy/commit/d3ca384ca2e5f58239a86e1ac4f5b42d3218d3c2))
- separate out the Sound class into its own file (using ES Module syntax to export)
- add to `src/main.js` to import new sound class & use Sound class

## 3) Include stampit library (npm package)
- using [this guide](https://rollupjs.org/guide/en/#with-npm-packages)
