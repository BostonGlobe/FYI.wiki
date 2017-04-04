* Be wary of your page load time. A lot of time you’ll find that editors/writers want a lot of whiz-bang for their project. And while that’s cool and you should aim to make your projects engaging, definitely take a hard look at what that means for your project. For example, we don’t load in lots of big GIFs or videos in the header because it would either slow down the page significantly or result in a blank page.

* [Performance budgets](http://v3.danielmall.com/articles/how-to-make-a-performance-budget/) can be a good way to keep track of load times for larger projects. It’s also a great way to tangibly show the impact of performance to non-devs/designers on your team.

* Use the network page to look at load times. Use browsersync to simulate throttling if you want to send a local link out.

* Optimize your image dimensions and file sizes. This is number one for bloated pages. Use awesome tools like optimizilla. Apply lazy loading and picture-fill if you have a media-heavy piece.

* Font loading can be performant! We have a system in place on apps already, so let’s go over it. Because custom web fonts can be a huge drag on performance, we only try and render them after the files have loaded. We use font face observer to notify us (this also helps us fight [FOIT](https://css-tricks.com/fout-foit-foft/)). We also have A LOT of fonts, so in order to reduce the load, we only call the fonts we need for that specific project. This results in some not-so-semantic CSS but hey, fast fonts.

* Perceived performance: need to make something that’s going to take forever to load anyways? It happens. We forgive you. But don’t rely on a cute bouncing logo (sorry burger warrior) to keep your users waiting. Try loading in a skeleton or a non-interactive screenshot of your component until it can be fully rendered. Basically, avoid blank pages/components as much as possible.

* Don’t always assume your user is loading JS. Or rather, don’t assume that JS has loaded completely. Obviously this is going to muck up some stuff, but a user should be able to get the idea of your story without needing JS (progressive enhancement FTW). Also keep an eye on your CSS -- don’t hide important stuff by default and rely on JS to unhide it. We have a class that is injected on the html element when JS is loaded to help you with styling.

* CSS is a feature. The only thing that should be assumed about a web page is that it has HTML. CSS is super powerful and can do so many cool things now that we once had to rely on JS for. But keep in mind that some CSS things are heavier than others. Certain filters and transforms require a bit more effort to render than others.