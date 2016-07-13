Welcome to the ImageNeuralNet wiki!
Below is a current IFF development plan:


Key methods:
  transponse(data, width)
  image_structure(image, image_width)

Methods w/o metadata:

  Methods working with only image (w\o files):
    generate_empty_image(width, height)
    draw_image(image, image_width, canvas_width = 500, canvas_height = 500)
    max_image_w_value(image)
    max_image_h_value(image)

  Methods working with files:
    openimagefile(filename, width)
    save_image(image, filename)
    draw_image_file(filename, image_width, canvas_width = 500, canvas_height = 500)
    paint_image(canvas_width = 500, canvas_height = 500)
    extract_image_from_painted_image(drawed_image_filename)
    paint_image_and_save_to_file(filename)
  

Methods with metadata:
  save_image_with_metadata(image, image_width, filename)
  extract_image_from_image_with_metadata(filename)
  extract_image_width_from_image_with_metadata(filename)
  

Need to modified/rewrite the next methods:
  Methods for painting image:
    paint_image(canvas_width = 500, canvas_height = 500) #In a fact it is a half of required method, because paint and save painted points to file 'positions.txt'. A whole/full method should return a image and don't use this file.
    extract_image_from_painted_image(drawed_image_filename) #need to merge the next methods: paint_image and extract_image_from_painted_image. And resul will be a full method.
    paint_image_and_save_to_file(filename) # this is a full method, but it's implemented through the crutches (and main crutch is using 'positions.txt' file). Need rewrite the method without using the file 'positions.txt' 
  As a result it's necessary to rewrite the code of these three methods and merge it into one method with paint image functionality which not use a file 'positions.txt' as a crutch, and return in result an image or image_file.
      
Pursuing the goal - to switch to the new image file structure I tought that it's necessary to write some methods, but the correletions between methods working with old image file structure and methods working with new image file structure shows that all theold methods have their new counterparts/equivalents:
    openimagefile(filename, width) ==  extract_image_from_image_with_metadata(filename)  +  extract_image_width_from_image_with_metadata(filename)
    save_image(image, filename)    ==  save_image_with_metadata(image, image_width, filename)

The next iterations of the Image File Format (IFF) Structure developing suggests the next steps:
  - addition colors to IFF. Now we have only black/white version. This step suggests changing image_structure and changinh image file format structure (discussed now how to do it)
    Also need to add the next methods:
  - addition data compressing. This step suggests in first head - defining with compressing methods, and in second head, respectively - changing image_structure  and changing image file format structure.
  

New image structure:
  image_width
  colors mode (b/w, grayscale, color)
  compression mode (w/o compression, compression method, kind of a compression mode)
  data:
    list of lists pixels ???
    list of the colors used in image
  compression data