# 0.10.0 April

* code cleaning
* remove all color attributes (fillRed, strokeBlue, etc)
* custom clip
* incorrect hit area (pixelRatio+clip scenario) (https://github.com/ericdrowell/KineticJS/issues/884) (https://github.com/ericdrowell/KineticJS/issues/888)
* clipping regions + shadows causes JS error
* stroke for Sprite
* Minification friendly
* Otherwise, when applying opacity or shadows to a container level, the result is not correct

## Then:

* transforming tool
* Add OnUpdate callback for tweens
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