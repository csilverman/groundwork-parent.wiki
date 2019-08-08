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

