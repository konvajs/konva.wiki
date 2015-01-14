
* for attrs that require a width and height, or x and y, enable overloaded for these cases only.
* change layer while dragging. https://github.com/ericdrowell/KineticJS/issues/601#issuecomment-51738000
* node.fire('foo.bar') does not work if you fire an event with a namespace.  this hsould trigger node.on('foo'), node.on('foo.bar'), and node.on('.bar');
* layer.show() hide() causes mouseout and contentMouseout events.  maybe we shouldn't physically remove the layer from the dom (maybe try visibility hidden instead)
* shape.size() doesn't work.  overloader is probably not hooked up.
* it's not possible to define custom filters because of the Node dependency order issue https://github.com/ericdrowell/KineticJS/issues/796#issuecomment-34138750  Need to come up with a clean way to solve this. 
* pixel ratio issue with cache https://github.com/ericdrowell/KineticJS/issues/750
* if line points are undefined, you get a js error
* drag and drop layer issues. https://github.com/ericdrowell/KineticJS/issues/404#issuecomment-23283575
* text defaults are pretty terrible.  Should default to black color, etc.
* provide config option to only apply shadows to the fill, and to apply opacity to both fill and stroke without the buffer canvas, for perf reasons.
* cornerRadius should work for Line, and all shapes.  When shapes have cornerRadius defined, it should use the Line algorithm.  Shapes dependent on this would be Rect, Wedge, Line (Spline), Polygon (Blob) close this pull request when done: https://github.com/ericdrowell/KineticJS/pull/158
* support rgba with util color getter
* clipping regions + shadows causes JS error       
* Otherwise, when applying opacity or shadows to a container level, the result is not correct
* mouse events don't work with strokeScaleEnabled https://github.com/ericdrowell/KineticJS/issues/530
* off() with no param should remove all listeners https://github.com/ericdrowell/KineticJS/issues/229
* auto handle listening = true/false for performance https://github.com/ericdrowell/KineticJS/issues/483#issuecomment-18832158

* see if it's possible to force subscribe on events to improve performance
* new distortion transform based on https://github.com/ericdrowell/KineticJS/pull/514
* unit test for filter applied to image with set width and height https://github.com/ericdrowell/KineticJS/commit/0c38e3cf391e80195af29bc2b75e3e967748c62b
* remove animation._handleAnimation.  make sure only one RAF is active at a time.
* Animations should hook into clip region.  https://github.com/hugo-agbonon/KineticJS/commit/28856e7ba739cb5058466b1169e72d6f54926764
* when dragging and dropping, render the hit graph, but do not fire mouse events.  This enables people to write custom collision detection algos.  Also, it is currently not possible to detect mouse events on shapes that are animating 
* if cropping an image, auto set width and height if width and height aren't set.  Otherwise, the image width and height is defaulted to the original image width and height
* need a public node.setTransform() method, and possibly also a node.setAbsoluteTransform() method https://github.com/ericdrowell/KineticJS/pull/566
* drag and drop + moveTo https://github.com/ericdrowell/KineticJS/issues/122
* applying filters to a resized image has the wrong result https://github.com/ericdrowell/KineticJS/pull/157
* toDataURL generates black background for jpg mimetype (this was fixed before).  Moved the manual tests to unit tests.  Will need to update these tests as well
* moveTo() needs to reassign animation nodes
* circle radius of zero still renders https://github.com/ericdrowell/KineticJS/issues/372
* destroy() needs to also remove event handlers etc.
* ability to access a node's tweens.  Maybe even support tween selectors.
* create special animation mechanism when the layer only contains sprites https://github.com/ericdrowell/KineticJS/issues/700
* Kinetic.Text() with no config throws exception
* consider enabling an array of nodes for a tween.  It would be interesting to be able to tween the same properties of multiple nodes with a single tween.
* need to rework opacity mechanism.  if you have two shapes layered on top of eachother inside of a layer, and you set the layer opacity to 0.5, you'll be able to see the bottom shape below the top shape, because 0.5 was applied to each shape individually.  This is incorrect.
* ability to tween multiple nodes with a single tween to ensure that the nodes are tweened together
* tween setAttr, removeAttr, setDuration, setEasing, etc.
* tween color stops
* fill pattern which is offset and has no-repeat option has distorted edges.   https://github.com/ericdrowell/KineticJS/issues/277#issuecomment-13536935
* animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
* multiple tweens on the same node seems broken in the manual tests.  see 'simple tween' test
* getWidth() getHeight() for all shapes where possible (https://github.com/ericdrowell/KineticJS/issues/525)
* rect rounded corners can accept an array.  images should also be able to use rounded corners
* Text gradients and patterns
* take a second look at extend() https://github.com/ericdrowell/KineticJS/pull/497
* text vertical align (have to get this in because a lot of people need it)
* investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
* new once() method
* ability to blend shapes together, i.e. composites such as multiply
* mousewheel click and scroll support   
* MSGesture and MSPointer events for IE10
* true multi touch
* full screen mode
* Animation and FRAF + use more than one instance: https://github.com/ericdrowell/KineticJS/issues/494
* Node proportion sync: https://github.com/ericdrowell/KineticJS/issues/225