### General
* Gifs are heavy assets. You should always consider the performance impact of using a gif before deciding to use a gif.
* Gifs are best suited for line-art styles animations, or animations with limited color counts. Avoid photo-realistic gifs with many colors if possible.

### Optimization
* All gif file should be optimized to reduce file size before being put on the site. 
* Shoot to have gifs be no larger than ~1MB.
* The widest a gif needs to be for use on the homepage is 565px, which is full width at the 640px breakpoint.
* The number of animation frames can create very large files. Depending on the animation, removing every third or fourth frame can save space without a perceptible difference. Even beyond that, take the less is more approach to your gif. Can it be shorter and still convey the same thing?
* When exporting a gif, reducing the color palette can help save space. For example, a pure black and white gif can be exported using a 2-color palette. Most animations can be accurately exported with a 32-64 color palette.

### Required Reading
* [7 tips for designing awesome gifs](http://blog.invisionapp.com/7-tips-for-designing-awesome-gifs/)
* [ways to optimize an animated gif](https://design.tutsplus.com/tutorials/10-ways-to-optimize-an-animated-gif-file--psd-34649)

### Enhancement considerations and alternative solutions
* Consider developing a progressively enhanced approach to gifs, loading a static image by default on smaller/mobile devices and then using JS to replace the static default with a gif.
* Consider using auto-played looped video that falls back to a static image on mobile. This is all dependent on the use of the gif: if the animation is necessary to understand something or if it’s just for “pop”. Mp4 and webm video formats are often smaller and more performant than gifs, especially for photo-realistic videos.
* [Use flipbook.js](https://github.com/russellgoldenberg/flipbook.js)
