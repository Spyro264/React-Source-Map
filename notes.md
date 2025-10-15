# What is Source Map ?

- Source map is a JSON file which maps minified or complied code back to its original source code . It's mainly used in development and debugging

# Why We Use SourceMap ?

- When you deployed code ot production it is often compressed (minified) to improve the performance
- This makes the code harder to debug coz names and function names might be obfuscated.
- Source map allows us to map the minified code to its original source code . so you can see the original code in browser dev tools when debugging.

# original source code

```
const greet = () => {
  console.log("hiiii");
};
```

# Minified Version

```
var greet=function(){console.log("hiiii")};
```

# Source Map

```
{"version":3,"file":"script.min.js","names":["greet","console","log"],"sources":["../script.js"],"sourcesContent":["// script.js\n\nconst greet = () => {\n  console.log(\"hiiii\");\n};\n"],"mappings":"aAAA;AAEA,GAAM,CAAAA,KAAK,CAAG,QAAAA,CAAA,CAAM,CAClBC,OAAO,CAACC,GAAG,CAAC,OAAO,CACrB,CAAC","ignoreList":[]}
```

- When we want to debug . js uses this source map to map the minified code back to its oroginal source code .
- Source Map is generated using tools like webpack , Tesrer , babel that generate source maps during the build process.
- Source Map is stored in the mified file via comment at the end like this

```
//# sourceMappingURL=script.min.js.map

```
