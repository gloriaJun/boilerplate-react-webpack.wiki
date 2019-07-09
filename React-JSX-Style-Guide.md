Code Style based on `eslint-config-airbnb`.

[Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/blob/master/react/README.md#class-vs-reactcreateclass-vs-stateless)
- https://github.com/airbnb/javascript/blob/master/packages/eslint-config-airbnb/rules/react.js
- https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb/rules


> ### Why you’ll need Linting and Formatting?
> - Clean code
> - Easily find errors, typos, syntax errors
> - Follow the best practices
> - Warning on using deprecated/harmful methods
> - Have a consistent style in code across the team
> - Avoid committing ‘harmful’ code like console.log
> - Make PR awesome, less headache for reviewers!


## Basic Rules

- Only include one React component per file. ([react/no-multi-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-multi-comp.md#ignorestateless))
- Allow arrays and objects only if it is explicitly noted what array and object contains, using arrayOf, objectOf, or shape. ([react/forbid-prop-types](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/forbid-prop-types.md))

## Naming

#### Extensions
Use `.jsx` extension for React components. ([react/jsx-filename-extension](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-filename-extension.md))

#### Filename
Use PascalCase for filenames. E.g., ReservationCard.jsx.

#### Component Naming
Use the filename as the component name. For example, ReservationCard.jsx should have a reference name of ReservationCard. 
However, for root components of a directory, use `index.jsx` as the filename and use the directory name as the component name:
```javascript
// bad
import Footer from './Footer/Footer';

// good
import Footer from './Footer';
```

#### Higher-order Component Naming
Use a composite of the higher-order component’s name and the passed-in component’s name as the displayName on the generated component.
```javascript
export default function withFoo(WrappedComponent) {
  function WithFoo(props) {
    return <WrappedComponent {...props} foo />;
  }

  const wrappedComponentName = WrappedComponent.displayName
    || WrappedComponent.name
    || 'Component';

  WithFoo.displayName = `withFoo(${wrappedComponentName})`;
  return WithFoo;
}
```

#### Props Naming
Avoid using DOM component prop names for different purposes.


## PropType
Always define explicit defaultProps for all non-required props.
> propTypes are a form of documentation, and providing defaultProps means the reader of your code doesn’t have to assume as much. In addition, it can mean that your code can omit certain type checks.

```javascript
function SFC({ foo, bar, children }) {
    return <div>{foo}{bar}{children}</div>;
  }
  SFC.propTypes = {
    foo: PropTypes.number.isRequired,
    bar: PropTypes.string,
    children: PropTypes.node,
  };
  SFC.defaultProps = {
    bar: '',
    children: null,
  };
```

#### prop-types-exact
[prop-types-exact](https://www.npmjs.com/package/prop-types-exact)to help prevent bugs.

```javascript
import PropTypes from 'prop-types';
import exact from 'prop-types-exact';
 
function Foo({ foo, bar }) {
  return <div>{foo}{bar}</div>
}
Foo.propTypes = exact({
  foo: PropTypes.string,
  bar: PropTypes.number,
});
 
<Foo foo="hi" bar={3} /> // no warnings
<Foo foo="hi" bar={3} baz="extra" /> // propTypes warning!
```





## Use Functional Component, if you don't use `state` or `LifeCycle API`.

```javascript
function Listing({ hello }) {
  return <div>{hello}</div>;
}
```

## Ordering
Ordering for class extends React.Component: ([react/sort-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/sort-comp.md))

1. optional static methods
2. constructor
3. getChildContext
4. componentDidMount
5. componentDidUpdate
6. event handler (e.g on*** / handler***)
7. getter methods for render like getSelectReason() or getFooterContent()
8. optional render methods like renderNavigation() or renderProfilePicture()
9. render


## Refs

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
