This is how you create/edit objects using the FAZ class.

### Basic Object Functions

## create_object
`create_object(tag, image_path, x=0, y=0, width=100, height=100, opacity=255, layer=100, xScroll=1.0, yScroll=1.0, visible=True)`

Creates an object that is drawn onto the screen.
* `tag` - The name of the object (str)
* `image_path` - The directory to the image (str)
* `x` - X position (int, default 0)
* `y` - Y position (int, default 0)
* `width` - Width of image (int, default 100)
* `height` - Height of image (int, default 100)
* `opacity` - Transparency of image (int, min 0, max 255, default 255)
* `layer` - Layer of the image (int, default 100)
* `xScroll` - X position multiplier, based on mouse position (float, default 1.0)
* `yScroll` - Y position multiplier, based on mouse position (float, default 1.0)
* `visible` - Visibility of the image (bool, default True)

Example: `faz.create_object("character", os.path.join("images", "guy.png"), 100, 100, 255, 60, 1.4, 1.1)`

## change_image
`change_image(tag, image_path, width=None, height=None, opacity=None)`

Changes the image of an already existing object.
* `tag` - The name of the object (str)
* `image_path` - The directory to the new image (str)
* `width` - Width of image, does not change if None (int, default None)
* `height` - Height of image, does not change if None (int, default None)
* `opacity` - Transparency of image, does not change if None (int, min 0, max 255, default None)

Example: `faz.change_image("character", os.path.join("images", "guy2.png"), 255)`

## change_position
`change_position(tag, x=None, y=None)`

Changes the x and y positions of an already existing object
* `tag` - The name of the object (str)
* `x` - X position, will not change if None (int, default None)
* `y` - Y position, will not change if None (int, default None)

Example: `faz.change_position("character", 0, 0)`

## return_object
`return_object(tag)`

Returns an object
* `tag` - The name of the object (str)

Example: `deskData = faz.return_object("desk")`

## mouse_touching_object
`mouse_touching_object(tag)`

Returns True if mouse is hovering over an object
* `tag` - The name of the object (str)

Example: `mouseTouchingCharacter = faz.mouse_touching_object("character")`