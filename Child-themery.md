## Code examples

### Waypoints

This sets up a waypoint for any item with a class of `animate-this`. This could be useful for a page where things need to be animated or revealed as you're scrolling through.

```
	var discreteElements = document.getElementsByClassName('animate-this')
	for (var i = 0; i < discreteElements.length; i++) {
		new Waypoint({
			element: discreteElements[i],
			handler: function() {
				this.element.classList.add("animation");
			},
		offset: '50%'
		});
	}
```