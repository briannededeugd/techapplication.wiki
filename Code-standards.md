**Take time to decide the code style and standard that your team will adhere to during the rest of the project. Are you going to use es5 or es6? How are you going to setup your linting rules?**

# ⚙️ Code Standards
We have established code standards for the team to ensure that the written code, workflow and installing packages remain consistent in the repository.

### Code
* camelCase as naming convention
* Arrow functions
* Semicolons at line ends
* Single quotes, with the exception of:
  - Code blocks to clarify the code 
  - Comments to explain the code*

#### *Comments
For comments, install the 'Comment headers' plugin. To make the distinction between headers of sections and headers of code, we use `//header-lg` for large headers and `/header-sm` for smaller headers. For example, we'd use `//header-lg` to say, this section is for the routes. And we'd use `/header-sm` to say, this route is for the registration feature. That way, we've distinguished the types of code in such a way that it is easier to read and understand for our team members.

`//header-lg` example:

```js

/**========================================================================
 *                            Section Header
 *========================================================================**/ 
```

`/header-sm` example:

```js

/**----------------------
 *    Code Header
 *------------------------**/
```

`//` example: 

```js
// Line specific comment
```

### Commit messages

* FIX: for bug fixes
* COM: comments for clarification
* FEAT: new code / feature
* REF: refactoring to improve code
* ADD: create or edit map structure / add files

### Branches set-up:

`Yourname_Featurename`

For example: tristan_registreren

### npm packages to install as a dependency:
* mongoose
* dotenv
* bcrypt
* ejs
* env
* express
* mongodb
* nodemon
* slug

### npm packages to install as a dev dependency:
* eslint
* @typescript-eslint/parser
* @typescript-eslint/eslint-plugin

This is to ensure packages are consistent and to prevent multiple conflicts in the package(-lock).json.