# 0.7.5 Late February

* simplify layer.clear
* check text with stroke and shadow
* check shadow with scale (http://jsfiddle.net/qDPq8/3/)
* Shadow color not working as expected (http://jsfiddle.net/dod0tm6f/1/)
* provide config option to only apply shadows to the fill, and to apply opacity to both fill and stroke without the buffer canvas, for perf reasons.

# Then

### Cache and toImage problems

* HIDPI
	http://www.html5rocks.com/en/tutorials/canvas/hidpi/
	https://github.com/kzhdev/KineticJS/commit/bb51ffe701a84483bf82adca5618337e1b54f400
	https://github.com/ericdrowell/KineticJS/issues/750)
* check a case when shape is not not in layer and has opacity and stroke
* quality parametr while caching
* cache group inside another group. (see https://github.com/ericdrowell/KineticJS/issues/780)
* shape transformations are applied twice
* Cache canvas by default is not large enough to hold the entire transformed shape
* caching scaled image + pixelRatio. (https://github.com/ericdrowell/KineticJS/issues/889)
* also look here: http://jsfiddle.net/pronebird/76kuLhmu/
* check image stroke, cache, filter
* cache offset for stroke and shadow

### Sizes

* Konva.Line.getSize()
* Konva.Group.getSize()
* getBoundingClientRect
* Path Shape getSize returns 0 width 0 height


* optional buffer canvas
* transforming tool
* Custom clip function
* incorrect hit area (pixelRatio+clip scenario) (https://github.com/ericdrowell/KineticJS/issues/884)(https://github.com/ericdrowell/KineticJS/issues/888)
* stroke for Sprite
* Minification friendly
* Add OnUpdate callback for tweens
* node.fire('foo.bar') does not work if you fire an event with a namespace.  this hsould trigger node.on('foo'), node.on('foo.bar'), and node.on('.bar');
* clipping regions + shadows causes JS error
* Otherwise, when applying opacity or shadows to a container level, the result is not correct
* remove animation._handleAnimation.  make sure only one RAF is active at a time.
* if cropping an image, auto set width and height if width and height aren't set.  Otherwise, the image width and height is defaulted to the original image width and height
* moveTo() needs to reassign animation nodes and look at Tweens
* ability to access a node's tweens.  Maybe even support tween selectors.
* create special animation mechanism when the layer only contains sprites
* consider enabling an array of nodes for a tween.  It would be interesting to be able to tween the same properties of multiple nodes with a single tween.
* need to rework opacity mechanism.  if you have two shapes layered on top of eachother inside of a layer, and you set the layer opacity to 0.5, you'll be able to see the bottom shape below the top shape, because 0.5 was applied to each shape individually.  This is incorrect.
* multiple tweens on the same node seems broken in the manual tests.  see 'simple tween' test
* Text gradients and patterns
* text vertical align
* investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
* true multi touch
* full screen mode