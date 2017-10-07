#### Use Three in react

```js
import React from 'react';
import radium from 'radium';
import * as THREE from 'three';
import Wrapper from 'cat-components/lib/wrapper';

import Normalize from 'componentsShare/Normalize';

@radium
class Index extends React.Component {
  componentDidMount() {
    const camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.01, 10);
    camera.position.z = 1;

    const scene = new THREE.Scene();

    const geometry = new THREE.BoxGeometry(0.2, 0.2, 0.2);
    const material = new THREE.MeshNormalMaterial();

    const mesh = new THREE.Mesh(geometry, material);
    scene.add(mesh);

    const renderer = new THREE.WebGLRenderer({antialias: true});
    renderer.setSize(window.innerWidth, window.innerHeight);

    mesh.rotation.x += 0.01;
    mesh.rotation.y += 0.02;

    renderer.render(scene, camera);

    this.node.append(renderer.domElement);
  }

  render() {
    return (
      <div ref={node => (this.node = node)} />
    );  
  }
}
```

#### Use keyPress not use keyDown for submit
For detecting `enter`, use `keyPress`. Owing to Chinease.

#### Use `sqlite3` in `travis`.
```sh
sudo: false 
dist: trusty
language: node_js
node_js:
  - "node"
addons:
  apt:
    sources:
    - sqlite3
    - sourceline: 'ppa:travis-ci/sqlite3'
branches:
only:
  - master
cache:
yarn: true
```

#### Can not use `babel-polyfill` in `heroku`
- Add `node`, `yarn`, `npm` version to `package.json`.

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

#### Make a subpage with `react-router`
- pages.js
```js
export default [{
  title: 'Home',
  path: '/',
  Component: HomeContainer
}, {
  title: 'Time tracker',
  path: '/time-tracker/',
  Component: TimeTrackerContainer,
  pages: [{
    title: 'Add',
    path: '/',
    Component: TimeTrackerTimer
  }, {
    title: 'Timer',
    path: '/timer/',
    Component: TimeTrackerTimer
  }]  
}];
```

- router
```js
const renderPages = (parentPages, prefix = '/') => {
  const childRouter = Router({prefix});

  parentPages.forEach(({pages, path}) => {
    if(!pages)
      return childRouter.get(path, (ctx, next) => reactRender(
        <Index />, {
          js: 'index',
          ENV
        }   
      )(ctx, next));

    return renderPages(pages, path.slice(0, -1));
  }); 

  router.addRoutes(childRouter.getRoutes());
};
renderPages(pages);
```