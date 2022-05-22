```js
import esb from 'esbuild';
import sassModules from '@squirrelnetwork/esbuild-sass-modules-plugin';

await esb.build(
	{ bundle: true
	, sourceRoot: 'src/'
	, entryPoints: [ 'src/index.js' ]
	, outfile: 'build/app.js'
	, plugins: [ sassModules() ]
	}
);
```

In the example above, `sassModules()` is called without arguments, which means
that the default configuration will be used.

Here is the default configuration[^1]

```js
{ sass: // uses legacy renderSync() options; see note ^1
	{ importer: null
	, indentType: 'tab'
	, indentWidth: 4
	, linefeed: 'lf'
	, omitSourceMapUrl: false
	, outFile: undefined
	, outputStyle: 'compressed'
	, sourceMap: false
	, sourceMapEmbed: false
	, sourceMapRoot: undefined
	, functions: {}
	, charset: true
	, quietDeps: true
	, verbose: false
	, logger: sass.Logger.silent
	}
, postcss:
	{ use: false
	, plugins: []
	, custom:
		{ parser: undefined
		, stringifier: undefined
		, syntax: undefined
		}
	}
}
```

[^1]: dart-sass fails to compile in tests; see [dart-sass#1692](https://github.com/sass/dart-sass/issues/1692)