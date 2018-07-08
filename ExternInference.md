<This is work in progress>

Use compiler option `:infer-externs true`. 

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

Warnings:

```bash
~/coding/projects/conway$ lein cljsbuild once min
Compiling ClojureScript...
Compiling ["resources/public/js/compiled/app.js"] from ["src/cljs"]...
WARNING: Cannot infer target type in expression (. ev -clientX) at line 9 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ev -clientY) at line 9 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-elem createSVGPoint) at line 13 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-elem getScreenCTM) at line 14 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. (.getScreenCTM svg-elem) inverse) at line 14 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-point -x) at line 15 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-point -y) at line 16 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. svg-point matrixTransform matrix) at line 17 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. gpt -x) at line 18 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. gpt -y) at line 18 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. elem getBoundingClientRect) at line 121 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. rect -left) at line 122 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. rect -top) at line 123 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. (clojure.core/deref elem) getContext "2d") at line 139 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. c fillRect (* x sz) (* y sz) wd wd) at line 147 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ctx -fillStyle) at line 150 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
WARNING: Cannot infer target type in expression (. ctx -fillStyle) at line 155 /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs
Jul 05, 2018 10:32:01 PM com.google.javascript.jscomp.LoggerErrorManager println
WARNING: target/cljsbuild-compiler-1/inferred_externs.js:17: WARNING - name goog is not defined in the externs.
goog.DEBUG;
^^^^

Jul 05, 2018 10:32:01 PM com.google.javascript.jscomp.LoggerErrorManager println
WARNING: target/cljsbuild-compiler-1/inferred_externs.js:18: WARNING - name goog is not defined in the externs.
goog.isArrayLike;
^^^^

Jul 05, 2018 10:32:01 PM com.google.javascript.jscomp.LoggerErrorManager printSummary
WARNING: 0 error(s), 2 warning(s)
Successfully compiled ["resources/public/js/compiled/app.js"] in 12.783 seconds.
```

Note: There are some warnings that shouldn't be there. See:
https://dev.clojure.org/jira/browse/CLJS-2392


