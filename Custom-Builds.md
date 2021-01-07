If you like to build a custom **SVGPathCommander**, you also have the tools to build your own, here's a quick guide:
* create a new file `src/index-custom.js`;
* paste inside the content of `src/index.js` and customize to your need, probably using your own SVGPathCommander constructor;
* in your terminal navigate to the root of `svg-path-commander` and type

`npm run custom-build INPUTFILE:src/index-custom.js,OUTPUTFILE:path-to/svg-path-commander-custom.js,FORMAT:umd,MIN:false`

**Build Options**
* *INPUTFILE* - specify your custom build path, (create a copy of `src/index.js` to `src/index-custom.js` with your desired version);
* *OUTPUTFILE* - specify the path to the file you want to build into;
* *FORMAT* - specify either `umd`,`cjs`,`iife`, you know the thing;
* *MIN* - set `TRUE`/`FALSE` to minify the output or NOT.
