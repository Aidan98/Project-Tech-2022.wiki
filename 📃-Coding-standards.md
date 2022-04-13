# My coding standards
For this project I will be using HTML, CSS and Javascript. For each language I will try to stick to a set of standards or rules. These coding standards are enforced by my linter ESLint and various extensions that beautify my code (mentioned in [my code editor](https://github.com/Aidan98/Project-Tech-2022/wiki/%F0%9F%96%A5%EF%B8%8F-Code-editor).

## Javascript standards
For JS I use ES6 and try to adhere to the same coding standards as MDN where I can. So when coding I always try to make sure my code is using the expanded syntax, which makes code easier to follow and read. Here is an example of expanded syntax:

```javascript
function myFunc() {
  console.log('Hello!')
}

```
**and not this:**

```javascript
function myFunc() { console.log('Hello!') }
```
In this example normal functions are still being used, but I will be using arrow functions instead (when they don't result in errors 😬). Other examples of my coding standards are:
* No spaces after opening brackets — `(params)` and not `( params)`.
* Never using semicolons `;`, I personally find them ugly.
* Use camelcase when writing names for variables.
* Using `let` and `const` instead of `var`.

## Eslint configuration
Here is how I configured my linter, so that it would help me enforce the rules I have set for myself.
```javascript
module.exports = {
    'env': {
        'browser': true,
        'commonjs': true,
        'es2021': true
    },
    'extends': 'eslint:recommended',
    'parserOptions': {
        'ecmaVersion': 'latest'
    },
    'rules': {
        'indent': [
            'error',
            4
        ],
        'quotes': [
            'error',
            'single',
            {
                'allowTemplateLiterals': true
            }
        ],
        'semi': [
            'error',
            'never'
        ],
        'no-undef': [2, {
            typeof: true,
        }]
    },
    'globals': {
        'NodeJS': true
    },
};
```