## Variables

Use camelCase, like so:

```javascript
let testingVariable = 0;
```

Environment variables should be all uppercase SNAKECASE, as well as starting with "REACT_APP_" so that REACT is able to detect them, like so:

```
REACT_APP_TESTING_VARIABLE = "secret_key_123";
```

<sub>(Note that if an environment variable is either modified or created while running a development server, said server should be restarted to read those changes)</sub>

## Functions

For the following functions, use camelCase for their definition.

### Normal Functions

```javascript
const normalFunction = () => {
   console.log("hello world");
}
```

### Async functions

```javascript
async function helloAsync() {
   await console.log("hello world");
}
```

### React component

```javascript
function helloComponent ({ name }) {
   /* 
   A React component should be structured like this:
      - React Hook declaration
      - Variable declaration
      - Normal functions
      - Async functions
   */
   return (
      <p>Hello World { name }!</p>
   )
}
```

## Folder structure

Try to stick to the following folder schema:

![image](https://user-images.githubusercontent.com/57368067/162336393-c8f49bfd-40b3-4552-8404-a4882dfee91f.png)