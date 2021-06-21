### Introduction to TypeScript

- **TypeScript is a programming language developed by Microsoft. It is a typed superset of JavaScript, and includes its own compiler. Being a typed language, TypeScript can catch errors and bugs at build time, long before your app goes live.**
- TypeScript is not only a `language`, but also a `compiler` that compiles the code to JavaScript. TypeScript provides features for detecting errors in the compiling stage and compiles into vanilla JavaScript code. When you install TypeScript, you install the compiler and everything that are required to convert TypeScript to JavaScript.
- Runtime errors in JavaScript can be found early in development / compiling stage. However, TypeScript can't be executed by JavaScript environment. Browsers and Node.JS can't execute TypeScript. Therefore, it's important to always include JS files in HTML.
- `TypeScript adds`
	- Types
	- Use new JS features that still works in older browser
	- Non-JS features like `Interfaces` or `Generics`, which help us avoid more errors
	- Meta-programming features like `Decorators`
	- Rich configuration options
	- Modern tooling that helps even in non-TypeScript projects
- `dynamically typed` vs `statically types`
	- JavaScript is `dynamically typed`. We can change the type of variable during run-time. TypeScript is `statically typed`. We define the type of variable, and it cannot be changed during run-time.
	- TypeScript's type system only helps you during the development time, before it is compiled to JavaScript. It does not change the run-time code.
	- Overall, run-time checking of a variable type (`JavaScript`) is not as powerful as checking in development time (`TypeScript`).

### Core types (in both TS and JS)

- **number**
	- There is only one number type in TS and JS. No differentiation between integer, float, double... In JS and TS, all numbers are `floats` by default
	- `const` variable's value can't be changed
	- `let` variable's value can be assigned later

```typescript
// define the type first so it can't be assigned to a different type later
let number1: number;
number1 = 5;
```

- **string**
	- All text values (e.g., `'Hi'`, `"Hi"`)

- **boolean**
	- `true`, `false`

[![trusy_or_falsy](https://github.com/rbakker96/ft_transcendence/wiki/images/trusy_or_falsy.png)](https://github.com/rbakker96/ft_transcendence/wiki/TypeScript)

	- use double NOT to convert to true boolean representation

```typescript
// Converts Object to boolean. If it was falsey (e.g. 0, null, undefined, etc.), it will be false, otherwise, true.

!Object  // inverted boolean
!!Object // non inverted boolean so true boolean representation

// If you ⇒
console.log(navigator.userAgent.match(/MSIE 8.0/));
// returns either an Array or null

// But if you ⇒
console.log(!!navigator.userAgent.match(/MSIE 8.0/));
// returns either true or false

```

- **object**

```typescript
const person : {name: string, age: number} = {
name: "hello",
age: 25
};

//better to let TypeScript infer the object type
const person_better = {
	name: "hello",
	age: 25
};
```

- **array**

```typescript
// strict array
let activities: string[];
activities = ['Sports', 'Cooking'];

// mixed array
let activities_mixed: any[];
activities_mixed = ['Sports', 'Cooking', 123];
```

### TypeScript specific types

- **tuple**: fixed-length & fixed-type array

```typescript
const person_better : {
name: string;
age: number;
hobbies: string[];
role: [number, string] // it specifies that role will be a tuple type
} = {
name: "hello",
age: 25,
hobbies: ['Sports', 'Cooking'],
role: [2, 'author']
};

// push is an exception that will not be caught by TypeScript
person_better.role.push('admin');
```

- **enum**

```typescript
// convention to capitalise the enum name
// it automatically signs 0 to ADMIN, 1 to USER and 2 to READONLY
enum Role {
  ADMIN, USER, READONLY}

// option to custom define the starting value of the enums
enum Role {
	ADMIN = 5, USER, READONLY}
```

```javascript
// this is how it compiles to JavaScript
var Role;
(function (Role) {
    Role[Role["ADMIN"] = 0] = "ADMIN";
    Role[Role["USER"] = 1] = "USER";
    Role[Role["READONLY"] = 2] = "READONLY";
})(Role || (Role = {}));
```

- **any**
	- It can be any type, which needs to be avoided as much as possible. It takes away the benefits that TypeScript gives you
	- Only use it if you need run-time type checks

- **union**
	- Tell TypeScript that we are fine with more types
	- You might need to do additional run-time type checks to do different operations on different types

```typescript
function combine(n1: number | string, n2: number | string) {

  let result;
  if (typeof n1 === 'number' && typeof n2 === 'number') {
    result = n1 + n2;
  } else {
    result = n1.toString() + n2.toString();
  }
  return result;
}

const combinedAges = combine(20, 25);
console.log(combinedAges);

const combinedNames = combine('Max', 'Anna');
console.log(combinedNames);
```

- **literal**
	- types that are based on core types (`string`, `number`...) but you define a specific version for the type
	- It is common to be used together with the union type, where you can use more than one possible values

```typescript
function combine(n1: number | string, n2: number | string, conversionType: 'as-number' | 'as-string') {

  let result;
  if (typeof n1 === 'number' && typeof n2 === 'number' || conversionType === 'as-number') {
    result = +n1 + +n2;
  } else {
    result = n1.toString() + n2.toString();
  }
  return result;
}

const combinedAges = combine(20, 25, 'as-number');
console.log(combinedAges);

const combinedStringAges = combine('20', '25', 'as-number');
console.log(combinedStringAges);

const combinedNames = combine('Max', 'Anna', 'as-string');
console.log(combinedNames);
```

- **type aliases**
	- Not supported in JS, but a TS feature, so you don't need to repeat the union types
	- Similar to `typedef`

```typescript
type Combinable = number | string;
type ConversionDescriptor = 'as-number' | 'as-string';

function combine(n1: Combinable, n2: Combinable, conversionType: ConversionDescriptor) {

  let result;
  if (typeof n1 === 'number' && typeof n2 === 'number' || conversionType === 'as-number') {
    result = +n1 + +n2;
  } else {
    result = n1.toString() + n2.toString();
  }
  return result;
}
```

### function return types

- The same as variables, it's a good idea to let TS handle the type inference (only if you have a specific reason of setting the type)

```typescript
// example of how to set the type of a function return value
function add(n1 : number, n2 : number) : number {
  return n1 + n2;
}
```

- **void**
	- TS has `void` return type, which does not exist in JS

- **undefined**
	- If you try to access a value that does not exist, JS will return `undefined`.
	- TypeScript makes a differentiation between `undefined` and `void`. If a function does not return anything, it is `void` type and not `undefined`.
	- `undefined` is rarely used. `void` will be the standard type that is used when you don't return any value.

```typescript
function printResult(num: number) : void {
  console.log('Result: ' + num);
}

// rare usecase
function printResult2(num: number) : undefined {
  console.log('Result: ' + num);
  return;
}

function printResult2(num: number) : void {
  console.log('Result: ' + num);
  return;
}
```

- **function**
	- If we are creating a function pointer that points to a function, we need to specific about the type when creating the function pointer
```typescript
function add(n1 : number, n2 : number) : number {
  return n1 + n2;
}

let combineValue: Function;
combineValue = add;
console.log(combineValue(3, 4));
```

- **function type**
	- If we want to be more specific about how the function type looks like with a function pointer, we need to use a function type.

```typescript
function add(n1 : number, n2 : number) : number {
	return n1 + n2;
}
let combineValue: (a: number, b: number) => number;
combineValue = add;
console.log(combineValue(3, 4));
```

- **callback**
	- A function that is passed as a parameter to a function.

```typescript
// when you define a callback function to return void, it does not mean that the function can not return any value
// it means the callback function ignores any return value (if exists)
function addAndHandle(n1: number, n2: number, cb: (num: number) => void) {
  const result = n1 + n2;
  cb(result);
}

addAndHandle(10, 20, (result) => {
  console.log(result);
});
```

- **unknown**
	- more restrictive than `any` and a better choice between the two. It means that I don't know what will be stored there, but I know what I want to store there eventually.

```typescript
let userInput: unknown;
let userName: string;

userInput = 'max';
if (typeof userInput === 'string') {
  userName = userInput;
}
```

- **never**

```typescript
// function will crash the script and will never return anything
function generateError(message: string, code: number): never {
  throw { message: message, errorCode: code };
  // below type will also never return
  // while (true) {}
}

generateError('An error occurred', 400);
```

### TypeScript compiler

- **watch mode**
	- Tells TS to watch the file. If a file changes, it needs to recompile the code
	- `tsc app.ts --watch` or `tsc app.ts -w`

- `tsc --init`
	- Run the command in the directory **once** to initialise a TS project. TS will start managing all files with `tsconfig.json`
	- Afterwards, when we run `tsc`, TS will compile all `.ts` files in the directory

- **module**
	- add `"exclude": ["node_modulers]` in `tsconfig.json` to not compile certain files. For instance, we don't want to touch any code from third-party libraries.
		- It is set as a default setting to exclude `node_modules`. However, if you set `exclude` manually, you do need to include `node_modules`, because it will overwrite the default config.
	- add `"include": []` in `tsconfig.json` to only include certain files. When you set `include` manually, make sure that you include every file.
	- add `"files": []` in `tsconfig.json` to only include certain files

- **compilerOptions**
	- `"target": "es5"` option allows us to compile to older versions or not compile at all (for instance, another tool take care of compilation)
	- `"lib"` specifies which default objects and features TypeScript knows (for instance the DOM). Based on the `target`, the default has already included all the required objects for `lib`
	- `"sourceMap"` will generate TS files in the browser and set breakpoint. It is a good tool for debugging.
	- `outDir` will specify where the output files (`.js`) will be saved. The structure of the source folder will be replicated in the `outDir` folder.
	- `rootDir` specifies where the input files live. It will make sure that TS compiler only looks at that folder.
	- `noEmitOnError` sets to `false` if you are okay with generating JS files even when there are error. If set to `true`, if any file has an error, no TS files will be compiled into JS files. It is recommended to set to `true`.

- **strict compilation options**
	- It's beneficial to turn on `strict` options.
	- `"noImplicitAny"`. Raise error on expressions and declarations with an implied `any` type. It ensures that we are clear about the type of values we work in our code. TypeScript needs to be able to infer the data types. For a `variable`, it is okay to start with not setting a type, as TypeScript can track the setup of a variable.
	- `"strictNullChecks"`. Enable strict null checks. Be strict with variables that can potentially have a null value.
	- `"strictFunctionTypes"`. Enable strict checking of function types.
	- `"strictBindCallApply"`. Enable strict 'bind', 'call', and 'apply' methods on functions.
	- `"strictPropertyInitialization"`. Enable strict checking of property initialization in classes.
	- `"noImplicitThis"`. Raise error on 'this' expressions with an implied 'any' type.
	- `"alwaysStrict"`. Parse in a strict mode and emit "use strict" for each source file.

- **code quality options**
	- `noUnusedLocals`. Report errors on unused locals.
	- `noUnusedParameters`. Report errors on unused parameters.
	- `noImplicitReturns`. Report error when not all code paths in function return a value.

- **Debugging options on VSCode**
	- `ESLint`: ESLint is a static code analysis tool for identifying problematic patterns found in JavaScript code. It is built into most text editors.
	- `Prettier`: Code formatter.
	- `Debugger for Chrome`: debug with the browser with breakpoint and check variable values.

### resource
- [TypeScript Course for Beginners 2021](https://www.youtube.com/watch?v=BwuLxPH8IDs)
