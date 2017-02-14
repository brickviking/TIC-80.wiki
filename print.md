##print
print text [x y [color [fixed] ] ] -> text width

##Parameters:
* **text** : any string to be printed to the screen
* **x** : x [coordinate](coordinate) where to print the text
* **y** : y [coordinate](coordinate) where to print the text 
* **color** : the index (0-15) of the color in the [palette](palette) at the desired [coordinate](coordinate)  

##Output:
* **text width** : returns the width of the text in pixels.

##Description:
This will simply print text to the screen using the font defined in config.
* To use a custom rastered font, check out [font](font).
* To print to the console, check out [trace](trace).