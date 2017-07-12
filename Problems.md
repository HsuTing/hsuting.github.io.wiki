#### Use `watchman` in `Heroku`

- Add `https://github.com/jsteiner/heroku-buildpack-watchman` to Buildpack.
- `heroku-buildpack-watchman` must need to be before `nodejs`.

#### Use `production code` with `webpack`

- Add `new webpack.DefinePlugin({'process.env': {NODE_ENV: JSON.stringify('production')}})` in `plugins` of `webpack.config.js`.
- Add `process.env.NODE_ENV='production'` to the place where you want to show in `prodcution`.
- Remember that you can not use `import process from 'process'` in this file.

#### Use `createPaginationContainer`

- Remember that you must to add all functions to this `container`.
- The variables in `createPaginationContainer` which you use must be add in `QueryRenderer`.
- Need to add `pageInfo` in query.
- Add those:

  ```js
  shouldComponentUpdate() {
    return !this.props.relay.isLoading();
  }

  componentWillReceiveProps(nextProps) {
    if(JSON.stringify(this.props.data) !== JSON.stringify(nextProps.data))
      this.forceUpdate();
  }
  ```

#### Use `relay`

- Remember that you must add `id` to data.