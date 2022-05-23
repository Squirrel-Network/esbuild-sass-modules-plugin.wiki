This plugin supports three kinds of resolvers:

* Bundle
* Inline
* File

## Bundle Resolver
This is the default resolver.
It will build SASS sources from the provided path and will use [esbuild's css loader](https://esbuild.github.io/content-types/#css); a .css file will be generated which contains all the styles.

## Inline resolver
```js
import style from 'inline:./style.sass';
```
This will put the compiled output of SASS into `style` as a string.
Uses [esbuild's text loader](https://esbuild.github.io/content-types/#text).

## File resolver
```js
import style from 'file:./style.sass';
```
This will build the sass source and use [esbuild's file loader](https://esbuild.github.io/content-types/#external-file); an external .css file will be generated for every `file:` paths.
In this case, `style` is a string which represents the path to the css file.