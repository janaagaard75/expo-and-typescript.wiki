# Steps required to code in TypeScript

## 1. TypeScript, React Native TypeScript transformer and type definitions

    yarn add --dev --exact TypeScript @types/react @types/react-native react-native-typescript-transformer

It's of course optional to use the --exact switch. I just prefer micro managing the version of the packages that I'm using.

## 2. Configure React Native TypeScript Transformer

Add the following lines to `app.json` under `expo/packagerOpts`.

    "sourceExts": [
      "ts",
      "tsx"
    ],
    "transformer": "node_modules/react-native-typescript-transformer/index.js"

[The final `app.json`](https://github.com/janaagaard75/expo-and-typescript/blob/master/app.json)

## 3. [Add a `src/App.tsx` TypeScript component and make the root `App.js` use that component](https://github.com/janaagaard75/expo-and-typescript/commit/1580dce42691e59e1b1e0be6b85e2a8628cc8c72).

## 4. [Add type definitions for Expo](https://github.com/janaagaard75/expo-and-typescript/commit/26800d79eeabc4de42f5607d4cfbdd53a8232458). The type definitions in expo.d.ts still lack a lot of testing.