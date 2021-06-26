# Making a new object
Clone the guy or blueguy object and rename it

# Object.init()
This function creates a new table (Object.data) where all objects of this type are stored.
Afterwards some data is stored for reference in the level editor.

# Adding an object to the level editor
Object.name is the object's display name in the editor

## editor.importObject(category, object_name, object_new, object_model)
category - (string) name of the category the object will be placed in the editor

(ex: "FRUIT")

object_name - (string) the name of the object being added to the editor

(ex: "red apple")

object_new - (string) the name of the function used to instantiate a new instance of this object

(ex: "apple.new")

object_model - (string) the model to use when drawing this object in the editor (use what was returned by polygon.new)

(ex: "apple" for a model named "apple.soda")

# Object.new
The function used to instantiate a new instance of this object

# Object.draw
Whatever draw code associated with this object