## Create Project

```bash
mkdir webpack-for-react
yarn init -y
```

## Installation

### Install Dependencies

#### Install Webpack

```bash
yarn add -D webpack webpack-cli webpack-dev-server
yarn add -D cross-env rimraf
```

- cross-env : set environment variable to build
- rimraf : delete output directories and files

#### Install React

```bash
yarn add react react-dom 
```

#### Install Babel

```bash
yarn add -D @babel/core @babel/preset-env babel-loader @babel/preset-react
```

#### Install Style libraries

```bash
yarn add -D css-loader sass-loader style-loader node-sass
```

#### Install Plugins

##### html-webpack-plugin

[html-webpack-plugin](https://github.com/jantimon/html-webpack-plugin) be copied the `public/index.html` to `<buildDir>/index.html` and be injected the bundling files like 'css, js'.

```bash
yarn add -D html-webpack-plugin
```

##### mini-css-extract-plugin

> [extract-text-webpack-plugin](https://github.com/webpack-contrib/extract-text-webpack-plugin) deprecated.

[mini-css-extract-plugin](https://github.com/webpack-contrib/mini-css-extract-plugin) extracts CSS into separate files. It creates a CSS file per JS file which contains CSS. It supports On-Demand-Loading of CSS and SourceMaps.

```bash
yarn add -D mini-css-extract-plugin
```

## Create the config file

### babel.config.js

create a file named `<rootDir>/babel.config.js`.

```javascript
module.exports = function(api) {
  api.cache(true);

  return {
    presets: ['@babel/preset-env', '@babel/preset-react'],
  };
};
```

### webpack.config.js

create a file named `<rootDir>/webpack.config.js`.


```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

function resolve(dir) {
  return path.resolve(__dirname, dir);
}

module.exports = {
  entry: {
    main: resolve('src/index.js'),
  },
  output: {
    path: __dirname + '/dist',
    publicPath: '/',
    filename: 'bundle.[hash].js',
  },
  devtool: 'inline-source-map',
  module: {
    rules: [
      {
        test: /\.jsx?$/,
        include: resolve('src'),
        use: {
          loader: 'babel-loader',
        },
      },
      {
        test: /\.s?css$/,
        use: [
          {
            loader: 'style-loader',
          },
          {
            loader: 'css-loader',
            options: {
              modules: true,
              camelCase: true,
              sourceMap: true,
            },
          },
          {
            loader: 'sass-loader',
            options: {
              sourceMap: true,
            },
          },
        ],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: resolve('public/index.html'),
      filename: './index.html',
    }),
  ],
};
```

## Create the React App

### public/index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>React App</title>
</head>
<body>
    <div id="app"></div>
</body>
</html>
```

### src/index.js

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import './style.scss';

ReactDOM.render(<App/>, document.getElementById('app'),
);
```

### style.scss

```css
body {
  color: blue;
}
```

### src/App.js

```javascript
import React from 'react';
const App = () => {
  return <h1>Hello React App!!!</h1>;
};

export default App;
```

## Set NPM Script

create a file named `<rootDir>/package.json`.

```bash
 "scripts": {
    "start": "webpack-dev-server --mode development",
    "build": "webpack --mode production"
  },
```



