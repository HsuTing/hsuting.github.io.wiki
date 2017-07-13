# Npm package

## [Yarn](https://yarnpkg.com/)
Use like `npm`, but it is faster.

## [Yeoman](http://yeoman.io/)
Use it to generate default project.
```
npm install yo -g
yo (generator name)
```

## [nodemon](https://github.com/remy/nodemon)
- Rerun server when code is modified.
- Replace `nodemon` with `node` when you need to run server.

## [Gulp](http://gulpjs.com/)
A tool for helping to control your job.
- Add your tasks in `gulpfile.js`.

#### [gulp-exec](https://www.npmjs.com/package/gulp-exec)
Execute command.

#### [gulp-rename](https://www.npmjs.com/package/gulp-rename)
Rename file.

#### [merge-stream](https://www.npmjs.com/package/merge-stream)
Merge multiple tasks in one task.

#### [gulp-nsp](https://www.npmjs.com/package/gulp-nsp)
A gulp module that runs `Node` Security check.

#### [gulp-mocha](https://www.npmjs.com/package/gulp-mocha)
Use `mocha` to test data.

#### [gulp-istanbul](https://www.npmjs.com/package/gulp-istanbul)
Use `istanbul` to test code coverage.

#### [gulp-require-tasks](https://www.npmjs.com/package/gulp-require-tasks)
Get tasks from folder.

#### [gulp-watch](https://www.npmjs.com/package/gulp-watch)
Watch file change and do something.

#### [gulp-babel](https://www.npmjs.com/package/gulp-babel)
Use `babel`.

#### [gulp-clean](https://www.npmjs.com/package/gulp-clean)
Remove files and folders.

## [Eslint](https://github.com/eslint/eslint)
Use to check code style.
- `.eslintignore` is like `.gitignore`, but it is for `eslint`.

#### [eslint-config-google](https://github.com/google/eslint-config-google)
- Use google code style as default code style.

  ```
  {
      "extends": "google"
  }
  ```


#### [eslint-plugin-react](https://github.com/yannickcr/eslint-plugin-react)
- Use to set react plugin for `eslint`.

  ```
  {
    "plugins": [
      "react"
    ],
    "settings": {
      "react": {
        "pragma": "React",
        "version": "15.3"
      }
    }
  }
  ```

#### [babel-eslint](https://github.com/babel/babel-eslint)
- Use to check `es6` or `es7`.

  ```
  "parser": "babel-eslint",
  "parserOptions": {
    "ecmaVersion": 7,
    "sourceType": "module",
    "ecmaFeatures": {
      "objectLiteralDuplicateProperties": true
    }
  }
  ```

#### [eslint-import-resolver-babel-module](https://github.com/tleunen/eslint-import-resolver-babel-module)
- Use to check `babel-module-alias`.

  ```
  "settings": {
    "import/resolver": {
      "babel-module": {}
    }
  }
  ```

#### [eslint-watch](https://www.npmjs.com/package/eslint-watch)
- Watch file with `eslint`.

## Test

#### [mocha](https://github.com/mochajs/mocha)
- Test code.
```
mocha --reporter spec
```

#### [istanbul](https://github.com/gotwarlost/istanbul)
- Test code coverage.
```
istanbul cover (dirname)
```

###### Use `mocha` and `istanbul` at the same time
```
istanbul cover _mocha -- -R spec
```



## Complier

#### [babel](https://babeljs.io/)

- Compile `ECMAScript` to normal javascript.
- `babel-cli`: compile file with command line.
- `babel-loader`: for `webpack`.
- Presets

  | Name | Usage |
  |:----:|-------|
  | babel-preset-env | |
  | babel-preset-stage-0 | |
  | babel-preset-react | Use to compile react files. |
  | babel-polyfill | Can use `async` and `await`. |

- Plugins

  | Name | Usage |
  |:----:|-------|
  | babel-plugin-transform-object-assign | Let `object.assign` can be used. |
  | babel-plugin-transform-decorators-legacy | Let `decorator` can be used. |
  | babel-plugin-module-alias | let `alias` can be used. |
  | babel-relay-plugin | Use `graphQL` schema to compile file. |

#### [webpack](https://webpack.github.io/docs/)
- Compile javascript files and minify javascript files.
- List

  | Name | Usage |
  |:----:|-------|
  | babel-loader | Use babel to compile `es6`, `es7`. |
  | dsv-loader | Load `csv` in js. |

## [React](https://facebook.github.io/react/)
`react-dom` is needed.

#### [radium](https://github.com/FormidableLabs/radium)
- Use for react component style.
- Normalize css: [radium-normalize](https://github.com/mvila/radium-normalize)

#### [redux](https://github.com/reactjs/redux)
- Control data for `react`.
- [react-redux](https://github.com/reactjs/react-redux)
  - Some components of `react` for `redux`.

#### [react-router](https://github.com/reactjs/react-router)
- Router of react. It can refresh page without loading.

#### [react-icons](https://github.com/gorangajic/react-icons)
- Some popular icons sources with `react`.

#### [react-color](https://github.com/casesandberg/react-color)
- Color pickers.

## [Relay](https://www.npmjs.com/package/react-relay)
- A javascript framework for building data-driven `react` applications.
- If you use `graphQL` and `react`, it is recommended to use.
- See [here](https://facebook.github.io/relay/) to learn more.

#### [isomorphic-relay](https://www.npmjs.com/package/isomorphic-relay)
Server side render `relay`.

## [graphql](https://www.npmjs.com/package/graphql)
- The JavaScript reference implementation for `graphQL`, a query language for APIs created by `Facebook`.
- See [here](http://graphql.org/) to learn more.

## Server

#### [express](http://expressjs.com/zh-tw/)
- [middleware list](https://expressjs.com/en/resources/middleware.html)
- [debug](https://www.npmjs.com/package/debug)
  - Use to debug.
- [pug](https://pugjs.org/api/getting-started.html)
  - Make html with a easy way.
- [letsencrypt-express](https://github.com/Daplie/letsencrypt-express)
  - Make https server with free ssl.
- [express-graphql](https://www.npmjs.com/package/express-graphql)
    - Make graphql server.

#### [koa](https://github.com/koajs/koa)
- [middleware list](https://github.com/koajs/koa/wiki)

## Database

#### [sqlite3](https://github.com/mapbox/node-sqlite3)
Use `node.js` to control `sqlite3`.



## Animation
#### [eases](https://www.npmjs.com/package/eases)
#### [Ant motion](http://motion.ant.design/)



## Html editor
#### [draft.js](https://github.com/facebook/draft-js)
#### [medium-editor](https://github.com/yabwe/medium-editor)
#### [slate](https://github.com/ianstormtaylor/slate)



## Parser
#### [jsdom](https://github.com/tmpvar/jsdom)
- A `JavaScript` implementation of the WHATWG DOM and HTML standards, for use with `node.js`.
- Use this to parese website.

#### [csv](https://www.npmjs.com/package/csv)
Parse `csv`.

#### [query-string](https://github.com/sindresorhus/query-string)
Parse and stringify URL query strings.



## Converter
#### [json2csv](https://github.com/zemirco/json2csv)
Convert `json` to `csv` with column titles.

#### [urlencode](https://www.npmjs.com/package/urlencode)
`encodeURIComponent` with charset.

#### [cli-color](https://github.com/medikoo/cli-color)
Colors and formatting for the console.



## Make desktop app
- [electron](http://electron.atom.io/)
  - Use to build desktop app.
- [electron-packager](https://github.com/electron-userland/electron-packager)
  - Use to package `electron` app.



## [pre-commit](https://github.com/observing/pre-commit)
- This will run before `git commit`.
- Use in `package.json`:

  ```javascript
  {
    ...
    "pre-commit": [
    // add script in here
    ]
    ...
  }
  ```



## [concurrently](https://www.npmjs.com/package/concurrently)
Run multiple commands concurrently.



## favicon
Generate favicon with `node.js`.
#### [cli-real-favicon](https://www.npmjs.com/package/cli-real-favicon)

#### [favicons](https://github.com/haydenbleasel/favicons)



## fetch
Get data and post data.

#### [whatwg-fetch](https://github.com/github/fetch)
- Use in browser.

#### [node-fetch](https://github.com/bitinn/node-fetch)
- Use with `node.js`.



## write files

#### [mem-fs](https://github.com/SBoudrias/mem-fs)

#### [mem-fs-editor](https://github.com/SBoudrias/mem-fs-editor)
Help to use `mem-fs`.



## Bot

- [messaging-apis](https://github.com/Yoctol/messaging-apis)



## [js-cookie](https://github.com/js-cookie/js-cookie)
Use cookie in js.

## [validator](https://www.npmjs.com/package/validator)
Use to check `input` string.

## [file-saver](https://github.com/eligrey/FileSaver.js/)
Save file to local.

## [uuid](https://www.npmjs.com/package/uuid)
Generate `uuid`.

## [nodemailer](https://github.com/nodemailer/nodemailer)
Send email with other smtp server(like `gmail`).

## [consolidate.js](https://github.com/tj/consolidate.js)
Render template.

## [moment.js](http://momentjs.com/)
Parse, validate, manipulate, and display dates in JavaScript.

## [paypal-rest-sdk](https://github.com/paypal/PayPal-node-SDK)

## [chalk](https://github.com/chalk/chalk)
Terminal command color.

## [Inquirer.js](https://github.com/SBoudrias/Inquirer.js/)
A collection of common interactive command line user interfaces.