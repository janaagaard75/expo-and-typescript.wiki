# Setting up TypeScript in React Native

## 1. Add TypeScript, React Native TypeScript transformer and type definitions

Add TypeScript, type definitions for React and React Native and React Native TypeScript Transformer to the project.

```shell
yarn add --dev --exact TypeScript @types/react @types/react-native react-native-typescript-transformer
```

It's optional to use the --exact switch. I just prefer micro managing the version of the packages that I'm using.

## 2. Configure React Native TypeScript Transformer

Add the following lines to `app.json` under `expo/packagerOpts`.

```json
"sourceExts": [
  "ts",
  "tsx"
],
"transformer": "node_modules/react-native-typescript-transformer/index.js"
```

Don't know why it is necessary to append `/index.js` to the URL, but it has been so since version 19 of Expo.

[The final `app.json`](https://github.com/janaagaard75/expo-and-typescript/blob/master/app.json)

## 3. Write the App component in TypeScript

Create a `src` folder and move `App.js` to that folder, and rename the file to `App.tsx`. Since TypeScript has a syntax that is so similar to JavaScript it's not necessary to make any modifications to App.tsx.

Create a new `App.js` in the root of the project, and insert the following lines:

```javascript
import App from './src/App'

export default App
```

## 4. Add Type Definitions for Expo

Besides what React Native already has, Expo comes with a lot of additional APIs for your app. Unfortunately there aren't any type definitions for these APIs, and that makes it difficult to use them correctly in TypeScript. I have started on creating these type definitions, but bare in mind that they still lack a lot of testing.

Create a file `expo.d.ts` in the `src` folder and copy the content of this [`expo.d.ts`](https://raw.githubusercontent.com/janaagaard75/expo-sdk-with-type-definitions/master/expo.d.ts) to it.

I'm working on both improving these type definitions and trying to make it easier to add and update them.