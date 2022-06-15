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