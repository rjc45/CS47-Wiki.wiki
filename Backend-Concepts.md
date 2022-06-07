# React Hooks

## useEffect

```
useEffect( () => {
  // do something
}, []);
```

useEffect takes two different arguments - 

1. function - in this case we passed in an anonymous function

2. Dependency Array

> a. If you pass in no second argument, useEffect will be triggered on every re-render which can cause your app to infinitely re-render

> b. If you pass in an empty dependency array, this code will execute when the screen is first loaded and only then

> c. If you pass in a dependency, for example to a state variable, then it will execute whenever the state variable is changed