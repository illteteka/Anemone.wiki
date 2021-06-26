# Importing a new model
new_model_name = polygon.new(path_to_soda)

# polygon.new(path_to_soda, cache)
path_to_soda (string)

cache (boolean)

If cache is true, Anemone will rasterize the model and draw the rasterization instead of the vector version.

# polygon.draw(model, force)
model (string) - model to draw
force (boolean) - force draw the model as a vector despite being cached

# polygon.width(model)
returns (int) width of model

# polygon.height(model)
returns (int) height of model