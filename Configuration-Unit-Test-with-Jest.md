## Setup

### Add dependencies

```bash
npm install -D jest react-testing-library
# or
yarn add -D jest react-testing-library
```

### Add a npm script

```bash
{
  "scripts": {
    "test": "jest --config jest.config.js",
    "test:watch": "$npm_execpath test --watch",
    "test:coverage": "$npm_execpath test --coverage --colors"
  }
}
```

### Create the config file

`jest.config.js`

```javascript
module.exports = {
  // Automatically clear mock calls and instances between every test
  clearMocks: true,
  setupFiles: ['<rootDir>/tests/unit/testSetup.js'],
  setupFilesAfterEnv: ['react-testing-library/cleanup-after-each'],
  // collectCoverageFrom: ['src/**/*.{js,jsx}'],
  // moduleDirectories: ['src', 'node_modules'],
  moduleNameMapper: {
    '^@(.*)$': '<rootDir>/src/$1',
     // '^@components/(.*)$': '<rootDir>/src/components/$1',
     // '^@store/(.*)$': '<rootDir>/src/store/$1',
  },
  moduleFileExtensions: ['js', 'jsx', 'json'],
};
```

### Set EsLint Configuration

```javascript
// .eslintrc.js
module.exports = {
  // ...SKIP...
  globals: {
    jest: true,
    expect: true,
    beforeEach: true,
    afterEach: true,
    describe: true,
    it: true,
    test: true,
  },
};

```

## Running tests from npm script

### Run all tests (default)

```bash
npm run test
# or
yarn test
```

### Run tests with watch

```bash
npm run test:watch
# or
yarn test:watch
```

### Run only the tests that were specified with a pattern or filename

```bash
npm run test InputText
# or
npm run test tests/unit/components/InputText.test.js
# or
npm run test InputText.test.js
```

- [Jest - Running from the command line](https://jestjs.io/docs/en/cli#running-from-the-command-line)

## Libraries

### jest-silent-reporter
[jest-silent-reporter](https://github.com/rickhanlonii/jest-silent-reporter)

