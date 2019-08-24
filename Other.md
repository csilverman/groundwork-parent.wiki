## Adding scripts

WordPress comes with [a number of built-in scripts](https://developer.wordpress.org/reference/functions/wp_enqueue_script/). However, the built-in version of jQuery is incredibly old—1.11 or something; they're doing this for legacy reasons—so I've replaced it with a more modern version of jQuery. It also doesn't come with Waypoints. I've built both of these into Groundwork.

To invoke them, put the following into the child theme's `functions` file:

```
function wpb_adding_scripts() {
	wp_enqueue_script('jquery-masonry');
	wp_enqueue_script('waypoints');
}
add_action( 'wp_enqueue_scripts', 'wpb_adding_scripts' );  
```

### Scripts I've added

The following scripts are registered in Groundwork. To use, enqueue in the child theme using the provided identifier.
* [waypoints.js](http://imakewebthings.com/waypoints/) - `waypoints`
* [highlight.js](https://highlightjs.org) - `highlight-js` [1]

----

1. highlight.js also requires registering the stylesheet that contains the highlighting styles. Do this as follows: `wp_enqueue_style('highlight-js-style');`. The default stylesheet is the Agate theme (I might make this configurable in the future). The languages I've included support for are CSS, JS, YAML, Bash, PHP, JSON, Markdown, and HTML/XML. (I would have included support for Pug/Jade, but highlight.js—while it includes Fortran, Brainfuck, RenderMan RSL, and Microtik RouterOS script—does not support Pug/Jade.)