# 5.2.2 Late February
* rethink cache function
* new `hitStroke` property (for performace)
* typescript defs
* simplify layer.clear
* check text with stroke and shadow

# Then
* Custom clip https://github.com/ericdrowell/KineticJS/issues/575
* Path Shape getSize returns 0 width 0 height https://github.com/ericdrowell/KineticJS/issues/525#issuecomment-21231678
* Minification friendly https://github.com/ericdrowell/KineticJS/issues/331
* Cached Image does not show border anymore https://github.com/ericdrowell/KineticJS/issues/1041
* Shadow color not working as expected https://github.com/ericdrowell/KineticJS/issues/1036
* cache offset for stroke and shadow
* Font weight (bold) IE bug https://github.com/ericdrowell/KineticJS/issues/1001
* Shadow applied incorrect on scale https://github.com/ericdrowell/KineticJS/issues/960
* Problem with image.cache(). when scale is set https://github.com/ericdrowell/KineticJS/issues/957
* Add OnUpdate callback for tweens
* getBoundingClientRect https://github.com/ericdrowell/KineticJS/issues/903
* [FEATURE] Add `quality` param to cache function. https://github.com/ericdrowell/KineticJS/issues/763
* node.fire('foo.bar') does not work if you fire an event with a namespace.  this hsould trigger node.on('foo'), node.on('foo.bar'), and node.on('.bar');
* pixel ratio issue with cache https://github.com/ericdrowell/KineticJS/issues/750
* provide config option to only apply shadows to the fill, and to apply opacity to both fill and stroke without the buffer canvas, for perf reasons.
* clipping regions + shadows causes JS error
* Otherwise, when applying opacity or shadows to a container level, the result is not correct
* mouse events don't work with strokeScaleEnabled https://github.com/ericdrowell/KineticJS/issues/530
* new distortion transform based on https://github.com/ericdrowell/KineticJS/pull/514
* remove animation._handleAnimation.  make sure only one RAF is active at a time.
* Animations should hook into clip region.  https://github.com/hugo-agbonon/KineticJS/commit/28856e7ba739cb5058466b1169e72d6f54926764
* if cropping an image, auto set width and height if width and height aren't set.  Otherwise, the image width and height is defaulted to the original image width and height
* moveTo() needs to reassign animation nodes
* ability to access a node's tweens.  Maybe even support tween selectors.
* create special animation mechanism when the layer only contains sprites https://github.com/ericdrowell/KineticJS/issues/700
* consider enabling an array of nodes for a tween.  It would be interesting to be able to tween the same properties of multiple nodes with a single tween.
* need to rework opacity mechanism.  if you have two shapes layered on top of eachother inside of a layer, and you set the layer opacity to 0.5, you'll be able to see the bottom shape below the top shape, because 0.5 was applied to each shape individually.  This is incorrect.
* fill pattern which is offset and has no-repeat option has distorted edges.   https://github.com/ericdrowell/KineticJS/issues/277#issuecomment-13536935
* animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
* multiple tweens on the same node seems broken in the manual tests.  see 'simple tween' test
* getWidth() getHeight() for all shapes where possible (https://github.com/ericdrowell/KineticJS/issues/525)
* rect rounded corners can accept an array.  images should also be able to use rounded corners
* Text gradients and patterns
* text vertical align (have to get this in because a lot of people need it) https://github.com/ericdrowell/KineticJS/issues/281
* investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
* new once() method
* ability to blend shapes together, i.e. composites such as multiply
* MSGesture and MSPointer events for IE10
* true multi touch
* full screen mode
* Animation and FRAF + use more than one instance: https://github.com/ericdrowell/KineticJS/issues/494
* Node proportion sync: https://github.com/ericdrowell/KineticJS/issues/225