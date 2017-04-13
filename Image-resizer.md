If you aren't using Methode for images, here is a way to create optimized responsive images from command line.

### Requirements
* [Homebrew](https://brew.sh/)
* [GraphicsMagick](http://www.graphicsmagick.org)

``` brew install graphicsmagick ```

### Bash Setup
Store this function so you can use it from any directory:

* Fire up terminal 🔥
* Open your `bash_profile`: `open ~/.bash_profile`
* If you store your functions in `bash_rc`, open that instead.
* Paste the below function in that file:

```
img-resize() {
	mkdir optimized
	sizes=$@
	for i in *.jpg; do
		for size in $sizes; do
			if [[ "$size" = placeholder ]]
				then
					placeholder=optimized/$(basename $i .jpg)_placeholder.jpg
					gm convert -filter TRIANGLE -blur 40 -thumbnail 20 -unsharp 0.25x0.25+8+0.065 -quality 75 -interlace Line -define jpeg:fancy-upsampling=false -strip $i $placeholder
			fi
			if [[ "$size" =~ ^[0-9]+$ ]]
				then
					newfile=optimized/$(basename $i .jpg)_$size.jpg
					touch $newfile
					gm convert -filter TRIANGLE -thumbnail $size -unsharp 0.25x0.25+8+0.065 -quality 75 -interlace Line -define jpeg:fancy-upsampling=false -strip $i $newfile
			fi
		done
		echo 'resizing image...'
	done
	echo '--- images resized ---'
};
```

### Run
* **Note:** You may need to quit and restart terminal for the function to register if you're using it for the first time.

* `cd` into your image directory. Images will output to a folder called `optimized`. **Make sure your images are at least the resolution of the biggest size you'll be making (i.e. don't try to make a big image from a smaller image).**

* Run `img-resize [sizes]`

e.g `img-resize 400 800 900` will output `filename_400.jpg`, `filename_800.jpg`, `filename_900.jpg`

**Note:** Currently this tool only parses `jpg` images.

### Options
Passing the `placeholder` arg will output a very low-quality blurred image (`filename_placeholder.jpg`). This file will work well with [lazysizes](https://afarkas.github.io/lazysizes/).

e.g. `img-resize 200 500 750 placeholder`

### Using with Picturefill
This tool is great for creating optimized responsive images for [picturefill](https://scottjehl.github.io/picturefill/). Use the [placeholder](#options) option when you make your images. If you have questions about how to use picturefill and lazysizes, consult the [Using responsive images](using-responsive-images) doc.