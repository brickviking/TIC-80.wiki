## font
`font text, x, y, colorkey, char width, char height, fixed, scale -> width`

## Parameters:
* **text** : any string to be printed to the screen
* **x** : x [coordinate](coordinate) where to print the text
* **y** : y [coordinate](coordinate) where to print the text 
* **colorkey** : the colorkey to use as transparency.
* **char width** : Width of characters to use for spacing, in pixels
* **char height** : Height of characters to use for mutiple line spacing, in pixels.
* **fixed** : a flag indicating whether to fix the width of the characters, by default is not fixed
* **scale** : font scaling.

## Output:
* **text width** : returns the width of the text in pixels.

## Description:

This function will draw text to the screen using part of the spritesheet as the font. More specifically, sprite 256 is the ASCII character 0, 64 is uppercase A and so on. For an example of how this works check out the [In-Browser Demo](http://tic.computer/play?cart=20)

* To simply print text to the screen using the default font, check out [print](print).
* To print to the console, check out [trace](trace)