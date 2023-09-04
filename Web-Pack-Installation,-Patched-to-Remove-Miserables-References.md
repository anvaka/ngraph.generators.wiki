`webpack_config.js`:
```javascript
const webpack = require("webpack");
const TerserPlugin = require("terser-webpack-plugin");
const path = require("path");
module.exports = {
  entry: "./main.js",
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: "ngraph.js",
  },
  plugins: [
    new webpack.IgnorePlugin({
      resourceRegExp: /miserables/,
    }),
  ],
  optimization: {
    minimize: true,
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          mangle: true, // enable mangling
          format: {
            comments: false, // Remove comments
          },
        },
      }),
    ],
  },
  module: {
    rules: [
      {
        test: /ngraph\.generators\/index\.js$/,
        enforce: "pre", // Important: preload the jshint loader
        use: [
          {
            loader: "string-replace-loader",
            options: {
              search: "var createMiserables = require('miserables').create;",
              replace: "",
              strict: true,
            },
          },
          {
            loader: "string-replace-loader",
            options: {
              search: "miserables: createMiserables",
              replace: "",
              strict: true,
            },
          },
        ],
      },
    ],
  },
};
```

`main.js`:
```javascript
import ngraphGraph from "ngraph.graph";
import ngraphForcelayout from "ngraph.forcelayout";
import ngraphGenerators from "ngraph.generators";

global.window.ngraph = {
  graph: ngraphGraph,
  forcelayout: ngraphForcelayout,
  generators: ngraphGenerators,
};
```

```bash
rm -r dist node_modules package-lock.json package.json

npm install webpack webpack-cli terser-webpack-plugin string-replace-loader --save-dev

npm install ngraph.graph ngraph.forcelayout ngraph.generators

npx webpack --mode production
```