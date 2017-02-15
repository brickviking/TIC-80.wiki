##print
print text [x y [color [fixed] ] ] -> text width

##Parameters:
* **text** : any string to be printed to the screen
* **x** : x [coordinate](coordinate) where to print the text
* **y** : y [coordinate](coordinate) where to print the text 
* **color** : the color to use to draw the text to the screen  
* **fixed** : a flag indicating whether to fix the width of the characters, by default is not fixed

##Output:
* **text width** : returns the width of the text in pixels.

##Description:
This will simply print text to the screen using the font defined in config.
* To use a custom rastered font, check out [font](font).
* To print to the console, check out [trace](trace).