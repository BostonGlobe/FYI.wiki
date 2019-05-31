First and foremost, install the [**WAVE Accessibility browser extension**](https://wave.webaim.org/extension/). Use this to test the accessibility of your markup and make necessary corrections. Here are some other tips for writing more accessible HTML.

* **Color**: Check your contrasts and ranges. Use [this tool](https://webaim.org/resources/contrastchecker/).

* **Icons**: If a user needs to really know what an icon means to use it, don’t rely solely on that icon (unless it’s ubiquitous, like fb or twitter icon). Pair icons with text as much as possible. IF AN ICON IS CONTENT PUT IT INLINE IN THE HTML. Only use icons as bg elements if they’re redundant because they’re used with description text or they’re just flourishes. 

* **Hide decorative stuff**: If an html element is just for decoration (maybe a flourishy icon or a dividing line or something), be sure to hide it from screen readers with `aria-hidden="true"`

* Hiding an element with CSS but the content is important? Make sure it is only visually hidden. That means no display nones. We have some handy Stylus mixins for cases like this.

* **SVGs**: Make ‘em accessible to screen readers with aria attributes

* Make sure to have strong focus states. We love focus states.

* **Images**: always be alt-textin’

* SEMANTIC HTML IS ALWAYS GOOD. Why? I’m glad you asked. Let’s take out all the fanciness of a web page so it’s just raw HTML. Can you read it and know the general structure and hierarchy of the document? You should be able to if your html is using semantically correct elements. Beyond that, this is the NUMBER ONE way to make your web page accessible to screen readers. Many HTML elements have implicit aria roles, so the more semantic your structure is, the less work you have to do to make it accessible. Remember that the web always starts off accessible -- we’re the ones who break it.

* Don’t block keyboard navigation

* Make sure your body copy is readable. Don’t make text too small. Of course, you may need smaller text to establish hierarchy for things like overlines or small notes, but don’t set small text on something that would qualify as body copy.

* Put in necessary aria roles/attributes. Use them as much as possible to describe an element (don’t solely rely on css). For example, if you have a disabled button, don’t just style it disabled in the CSS, add a `disabled` attribute to it and target that attribute in your CSS.

* Skip to main content link (we already have it in place, but make sure it’s there if you’re doing a non-apps thing)

* **Forms**: don’t hide labels, don’t rely on placeholder text. Have user-friendly error states (i.e. don’t error an entire form only after trying to submit)

* Button elements are for in-page interactions, anchor links are for navigation