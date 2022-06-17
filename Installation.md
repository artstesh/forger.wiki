This section will be updated as soon as I have time, but if you encounter difficulties in installing and using Forger, feel free to write me [here](https://artstesh.ru).

Unfortunately, definition of types at nowadays typescript is not as easy as I would like to; so the installation requires a bit more actions than just `npm install`... Let's start.

### Jest

```console
   npm install @artstesh/forger -D
```
I hope you already have [Jest](https://kulshekhar.github.io/ts-jest/docs/getting-started/installation) installed, so we need to modify the jest.config.js a bit:

```typescript
   module.exports = {
     preset: 'ts-jest',
     globals: {
       'ts-jest': {
         astTransformers: {
           before: ['@artstesh/forger']
         }
       }
     }
   };
```

And... that's it! Not too much work, I believe) From this point you already can write your tests with Jest and Forger.

### Angular

<em>At this moment this approach works for Angular 12+.</em>

It seems that Angular doesn't like such approaches at all and made including of transformations really painful. So the instruction is going to be longer than for the Jest. For now I suppose to use [ng-custom-transformers](https://www.npmjs.com/package/ng-custom-transformers), but in future releases I'm going to simplify installation. Let's start

1. ```console npm i @artstesh/forger @angular-builders/custom-webpack ng-custom-transformers@1.0.2 -D ```
2. Create file `test-mod.webpack.config.js`(or any other name) in the root. You can put it anywhere, but be cautions at the step 3 and look thoroughly at the `path`.
```javascript
   const {AngularCustomTransformers} = require("ng-custom-transformers");   
   module.exports = (config, options, targetOptions) => AngularCustomTransformers.modifyConfig(config);
```
3. In `angular.json` change the `test` section
```json
{
    "architect": {
        // ...
        "build": {
            "test": "@angular-builders/custom-webpack:karma",
            "options": {
                "customWebpackConfig": {
                    "path": "./test-mod.webpack.config.js"
                }
                ...
            }
        }
    }
}
```
4. In `tsconfig.spec.json` add `plugins` section
```json
{
  "compilerOptions": {
  ...
    "plugins": [
      { "transform": "@artstesh/forger/lib/utils/transformer" }
    ]
  }
  ...
}
```
That's it.