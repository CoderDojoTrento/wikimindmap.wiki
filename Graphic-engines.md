

## Mindmapping toolkits

### mindmup mapjs

* [Github](https://github.com/mindmup/mapjs)
* [Demo](https://app.mindmup.com/map/new)
* [Commercial website](https://www.mindmup.com/)


- best found so far
- tree-like branches
- you can add images
- smart layout, adding / expanding nodes reposition other nodes smoothly
- multiple roots
- seems like most of what is available in the commercial version is also available open-source.
- mit licenced
- (has also editor)

- (David) tried compiling with [webpack example](https://github.com/mindmup/mapjs-webpack-example) worked on my machine


### text ot mind

https://tobloef.com/text2mindmap/


Converts tabuled text into mindmaps
- open source
- pretty simple
- mindmapsexpand in all directions, but we need tree-like maps



###  js mindmap

https://github.com/kennethkufluk/js-mindmap


- quite simple
- notdes expand in all directions, but we need more tree-like maps

### gojs

https://gojs.net/latest/samples/mindMap.html

- can't use, commercial license
- has nice mindmup cliassification style layout


## Physics: 

We probably don't need this stuff, I'm just putting it here for reference

### Matter.js

- good documentation


Interesting demos:

- [Composite manipulation](http://brm.io/matter-js/demo/#compositeManipulation)
- [rounde dcorners](http://brm.io/matter-js/demo/#rounded)
- [sleeping](http://brm.io/matter-js/demo/#sleeping)
- [soft body](http://brm.io/matter-js/demo/#softBody)



Need:

- proper axis constraint: NOT SUPPORTED, but [workaround seems possible](https://github.com/liabru/matter-js/issues/552)
- lock rotation [POSSIBLE](https://github.com/liabru/matter-js/issues/104)

- force fields POSSIBLE WITH PLUGIN, 
     - but maybe something is missing, see [this issue](https://github.com/liabru/matter-js/issues/511)

Maybe:

- angular constraints: 