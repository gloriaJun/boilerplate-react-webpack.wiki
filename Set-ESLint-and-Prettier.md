## Installation

```bash
yarn add -D eslint eslint-loader  babel-eslint eslint-config-airbnb eslint-plugin-import eslint-plugin-jsx-a11y
yarn add -D eslint-plugin-react eslint-plugin-react-hooks 
yarn add -D prettier eslint-config-prettier eslint-plugin-prettier 
```

## lint-staged

Run linters on git staged files

```bash
yarn add -D lint-staged 
```

### Add to package.json

Run linters before git commit

```bash
  "lint-staged": {
    "**/*.{js,jsx}": [
      "eslint --fix",
      "prettier --write",
      "git add"
    ]
  },
```
