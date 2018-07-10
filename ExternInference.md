
## Background

Clojurescript provides a pair of [tools] to aid with integrating third party JavaScript
library: a compiler option `:infer-externs` and file-level compiler flag `*warn-on-infer*`.

By adding `:infer-externs true` to your compiler config, you get externs automatically
generated in a file named inferred_externs.js in your :output-dir. For types where
Clojurescript is not able to infer its types, type hints are required for the externs
to be automatically generated. 
The `*warn-on-infer*` flag can be set to true to get a warning anytime the compiler 
cannot determine the types involved in dot form. (This is analogous to warn-on-reflect)

In advance compilation, inferred_externs.js file will be used, in addition to the extern
files specified by `:externs`.

[tools]: https://gist.github.com/swannodette/4fc9ccc13f62c66456daf19c47692799

## Using Externs Inference

Setting compiler option `:infer-externs true`. 

project.clj
```clojure
{:id "min"
     ...
     :compiler {... 
                :optimizations :none
                :infer-externs true
                ...}
     ...}
```

Set file level `*warn-on-infer*` to true 

grid.cljs
```clojure
...
(set! *warn-on-infer* true)
...
```

This is what I get when compiling code:

```bash
~/coding/projects/conway$ lein cljsbuild once dev
Compiling ClojureScript...
Compiling ["resources/public/js/compiled/app.js"] from ["src/cljs"]...
WARNING: Cannot infer target type in expression (. ev -clientX) at line 9 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ev -clientY) at line 9 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-elem createSVGPoint) at line 13 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-elem getScreenCTM) at line 14 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. (.getScreenCTM svg-elem) inverse) at line 14 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-point -x) at line 15 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-point -y) at line 16 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-point matrixTransform matrix) at line 17 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. gpt -x) at line 18 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. gpt -y) at line 18 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. elem getBoundingClientRect) at line 121 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. rect -left) at line 122 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. rect -top) at line 123 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. (clojure.core/deref elem) getContext "2d") at line 139 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. c fillRect (* x sz) (* y sz) wd wd) at line 147 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ctx -fillStyle) at line 150 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ctx -fillStyle) at line 155 src/cljs/conway/grid.cljs
Successfully compiled ["resources/public/js/compiled/app.js"] in 6.957 seconds.
```

It is a long list of warnings. 
It can be difficult to tell which object needs to be added to externs. 
The generated extern file is:

```js
~/coding/projects/conway$ cat resources/public/js/compiled/out/inferred_externs.js
console.log;
console.log.bind;
console.warn;
console.warn.bind;
console.error;
console.error.bind;
console.group;
console.group.bind;
console.groupEnd;
console.groupEnd.bind;
Object.out;
Object.out.println;
Object.error;
Object.error.println;
Object.exec;
Object.index;
HTMLDocument.prototype.getElementById;
var ReactDOM;
TypeError.prototype.toString;
goog.DEBUG;
var process;
process.hrtime;
var require;
var setTimeout;
var createReactClass;
var React;
var Java;
Java.type;
```

I happen to know (using pseudo-names option) that createSVGPoint was renamed - 
so I added a type hint in the code like so:

```clojure
(defn- svg-pos [client-pos ^js/SVGElement svg-elem]
  ...)
```

On compiling the code again, the methods associcated with SVG element were included in the externs.
The externs that I need to resolve the problem with createSVGPoint is there.

```js
Object.inverse;
Object.x;
Object.y;
Object.matrixTransform;
var SVGElement;
SVGElement.prototype.createSVGPoint;
SVGElement.prototype.getScreenCTM;
```

But there are still a lot of compiler warnings - increasing the chance that I may miss out on externs
that I must additionally supply.

```bash
~/coding/projects/conway$ lein cljsbuild once dev
Compiling ClojureScript...
Compiling ["resources/public/js/compiled/app.js"] from ["src/cljs"]...
WARNING: Cannot infer target type in expression (. ev -clientX) at line 9 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ev -clientY) at line 9 src/cljs/conway/grid.cljs
WARNING: Adding extern to Object for property inverse due to ambiguous expression (. (.getScreenCTM svg-elem) inverse) at line 14 src/cljs/conway/grid.cljs
WARNING: Adding extern to Object for property x due to ambiguous expression (. svg-point -x) at line 15 src/cljs/conway/grid.cljs
WARNING: Adding extern to Object for property y due to ambiguous expression (. svg-point -y) at line 16 src/cljs/conway/grid.cljs
WARNING: Adding extern to Object for property matrixTransform due to ambiguous expression (. svg-point matrixTransform matrix) at line 17 src/cljs/conway/grid.cljs
WARNING: Adding extern to Object for property x due to ambiguous expression (. gpt -x) at line 18 src/cljs/conway/grid.cljs
WARNING: Adding extern to Object for property y due to ambiguous expression (. gpt -y) at line 18 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. elem getBoundingClientRect) at line 121 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. rect -left) at line 122 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. rect -top) at line 123 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. (clojure.core/deref elem) getContext "2d") at line 139 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. c fillRect (* x sz) (* y sz) wd wd) at line 147 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ctx -fillStyle) at line 150 src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ctx -fillStyle) at line 155 src/cljs/conway/grid.cljs
Successfully compiled ["resources/public/js/compiled/app.js"] in 6.681 seconds.
```

