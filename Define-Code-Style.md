Code Style based on `eslint-config-airbnb`.

[Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/blob/master/react/README.md#class-vs-reactcreateclass-vs-stateless)

> ### Why you’ll need Linting and Formatting?
> - Clean code
> - Easily find errors, typos, syntax errors
> - Follow the best practices
> - Warning on using deprecated/harmful methods
> - Have a consistent style in code across the team
> - Avoid committing ‘harmful’ code like console.log
> - Make PR awesome, less headache for reviewers!

#### Use Functional Component, if you don't use `state` or `LifeCycle API`.

```javascript
function Listing({ hello }) {
  return <div>{hello}</div>;
}
```

#### Keep LifeCycle API ordering.

  1. optional `static` methods
  1. `constructor`
  1. `getChildContext`
  1. `componentWillMount`
  1. `componentDidMount`
  1. `componentWillReceiveProps`
  1. `shouldComponentUpdate`
  1. `componentWillUpdate`
  1. `componentDidUpdate`
  1. `componentWillUnmount`
  1. *clickHandlers or eventHandlers* like `onClickSubmit()` or `onChangeDescription()`
  1. *getter methods for `render`* like `getSelectReason()` or `getFooterContent()`
  1. *optional render methods* like `renderNavigation()` or `renderProfilePicture()`
  1. `render`

#### Always use ref callbacks

[react/no-string-refs](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-string-refs.md)
```javascript
// bad
<Foo
  ref="myRef"
/>

// good
<Foo
  ref={(ref) => { this.myRef = ref; }}
/>
```
