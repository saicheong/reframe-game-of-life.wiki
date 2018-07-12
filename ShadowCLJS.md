## A ClojureScript compiler
The [Shadow CLJS](http://shadow-cljs.org) is a ClojureScript to Javascript
compiler with a focus on simplicity and ease of use.

To install Shadow CLJS, you will need:
* [node.js]
* [npm] or [yarn]
* Java SDK (Version 8) from [OpenJDK] or [Oracle]
[node.js]: https://nodejs.org/
[npm]: https://www.npmjs.com/
[yarn]: https://www.yarnpkg.com/
[OpenJDK]: http://openjdk.java.net/install/
[Oracle]: http://www.oracle.com/technetwork/java/javase/downloads/index.html

This [browser example](https://github.com/shadow-cljs/quickstart-browser)
should get you started on using it for compiling ClojureScript for the browser.

## Using Extern Inference
A cool feature of Shadow CLJS is automatic generation of externs. I used this
when I encounter this error, which is all too common:

```bash
Uncaught TypeError: d.bd is not a function at app.js:471
```

All that is required is to add `:infer-externs :auto` to compiler options: 
```clojure
; shadow-cljs.edn
{...
 :builds
 {:app {...
        :compiler-options {:infer-externs :auto}
        ...}}}
```

On compile, I get the following warnings:

```bash
~/Programming/projects/conway$ npx shadow-cljs compile app
shadow-cljs - config: /Users/saicheong/Programming/projects/conway/shadow-cljs.edn  cli version: 2.4.11  node: v10.5.0
shadow-cljs - connected to server
[:app] Compiling ...
[:app] Build completed. (110 files, 81 compiled, 3 warnings, 15.37s)

------ WARNING #1 --------------------------------------------------------------
 File: /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs:12:19
--------------------------------------------------------------------------------
   9 |
  10 | (defn- svg-pos [client-pos svg-elem]
  11 |   (let [[x y] client-pos
  12 |         svg-point (.createSVGPoint svg-elem)
-------------------------^------------------------------------------------------
 Cannot infer target type in expression (. svg-elem createSVGPoint)
--------------------------------------------------------------------------------
  13 |         matrix (-> svg-elem .getScreenCTM .inverse)]
  14 |     (set! (.-x svg-point) x)
  15 |     (set! (.-y svg-point) y)
  16 |     (let [gpt (.matrixTransform svg-point matrix)]
--------------------------------------------------------------------------------

------ WARNING #2 --------------------------------------------------------------
 File: /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs:13:16
--------------------------------------------------------------------------------
  10 | (defn- svg-pos [client-pos svg-elem]
  11 |   (let [[x y] client-pos
  12 |         svg-point (.createSVGPoint svg-elem)
  13 |         matrix (-> svg-elem .getScreenCTM .inverse)]
----------------------^---------------------------------------------------------
 Cannot infer target type in expression (. svg-elem getScreenCTM)
--------------------------------------------------------------------------------
  14 |     (set! (.-x svg-point) x)
  15 |     (set! (.-y svg-point) y)
  16 |     (let [gpt (.matrixTransform svg-point matrix)]
  17 |       [(int (.-x gpt)) (int (.-y gpt))])))
--------------------------------------------------------------------------------

------ WARNING #3 --------------------------------------------------------------
 File: /Users/saicheong/Programming/projects/conway/src/cljs/conway/grid.cljs:16:15
--------------------------------------------------------------------------------
  13 |         matrix (-> svg-elem .getScreenCTM .inverse)]
  14 |     (set! (.-x svg-point) x)
  15 |     (set! (.-y svg-point) y)
  16 |     (let [gpt (.matrixTransform svg-point matrix)]
---------------------^----------------------------------------------------------
 Cannot infer target type in expression (. svg-point matrixTransform matrix)
--------------------------------------------------------------------------------
  17 |       [(int (.-x gpt)) (int (.-y gpt))])))
  18 |
  19 | (defn- grid-pos [svg-pos cell-size]
  20 |   (mapv #(.floor js/Math (/ % cell-size)) svg-pos))
--------------------------------------------------------------------------------
```
Just 3 warnings. Compare this to the
[warnings](https://github.com/saicheong/reframe-game-of-life/wiki/ExternInference#using-externs-inference) 
I get using Clojurescript compiler. It's nice. 

Add the `^js` type hint to externally defined type:

```clojure
(defn- svg-pos [client-pos ^js svg-elem]
  (let [[x y] client-pos
        svg-point (.createSVGPoint svg-elem)
        matrix (-> svg-elem .getScreenCTM .inverse)]
    (set! (.-x svg-point) x)
    (set! (.-y svg-point) y)
    (let [gpt (.matrixTransform svg-point matrix)]
      [(int (.-x gpt)) (int (.-y gpt))])))
```

Compile again.

```bash
~/Programming/projects/conway$ npx shadow-cljs compile app
shadow-cljs - config: /Users/saicheong/Programming/projects/conway/shadow-cljs.edn  cli version: 2.4.11  node: v10.5.0
shadow-cljs - connected to server
[:app] Compiling ...
[:app] Build completed. (110 files, 2 compiled, 0 warnings, 1.23s)
```

That's it! No more warnings.
