Setup variables are specified in the _SETUP.php file located in the child theme.

## General
* `TYPEKIT` - _string_. accepts a Typekit code, typically something like _oha7crf_
* `SITE__GOOGLEANALYTICS_CODE` - _strong_. Google Analytics code, typically something like _UA-XXXXXXXX-1_
* `SITE__CUSTOM_TITLE` - _string_. If set, this will replace the site title set in WordPress's Settings > General area. Typical use for this would be including markup in the site title—say, for a fancier title layout. (You can add markup to the WP site title field, but it'll be rendered as entities and look horrific.)

* `HEADER__USE_LOGO` - _string_. This should be a path that would go in an `img src=` attribute. If set, will display a graphic for the site masthead. Use this if you want to display a bitmap image in the masthead.
* `HEADER__USE_INCLUDE` - _string_. This should be a path that would go in a PHP `include()` statement. If set, will pull in a file and display the contents in the site masthead. I'm currently using this to display an SVG logo on my site, but the file could contain anything. Example: `define("HEADER__USE_INCLUDE", "/Users/chsilverman/Local Sites/zefram/app/public/wp-content/themes/groundwork-child/logo.html");`, where that file includes the SVG logo code. (Note: do **not** include any HTML other than the SVG code; the site title is already provided by WordPress, and should not be included in this file.)



## Homepage

* `HOMEPAGE__HAS_BLOGINTRO` - _boolean_. When true, this displays content under the masthead, only on the homepage. The content comes from from a page with a slug of "blogintro". This page needs to exist before the content will appear.
* `BLOG__EXCPT_ON_HOME` - _boolean_. When true, posts on homepage display an excerpt rather than the full post. Note that all other non-single pages, like search results and archives, always display the excerpt rather than the full post content.


## Blog post

* `POST__FEATUREDIMAGE_ShowOnSingle` - _boolean_. Determines whether or not the post's featured image appears on the permalink page.
* `POST__FEATUREDIMAGE_ShowInList` - _boolean_. Determines whether or not the post's featured image appears on a listing of blog posts (homepage, archive, category).
* `POST__FEATUREDIMAGE_ShowForThese` - _array_. This overrides `POST__FEATUREDIMAGE_ShowInList`. It's a list of classes, entered into a post's `post__classes` field. Any post with one of these classes will display the featured image in a post listing. [1]
* `POST__FEATUREDIMAGE_SIZE` - _string_. Specifies the size the featured image should be shown at (`large`, `original`, etc).
* `POST__SHOW_CAT_DESC` - _boolean_. If true, the post's category listing will include that category's description.
* `POST__GROUP_TITLE_AND_META` - _boolean_. If true, the post's title and meta are contained in a single block with a class of `post__headerblock`.

## Search results

* `SEARCH__PAGETITLE` - _string_. `<b>Results for</b> %s`.


## Custom content types

* `CTYPE__DONT_LINK_TITLE` - _comma-delimited string_. A list of slugs indicating content types where the post title should not link to an individual post. You might use this for a situation where you mainly need a list of items with very little content, and there's no additional content or reason to direct users to a permalink page.


------

1. It would probably make more sense to specify which posts display images on the basis of, say, the post's ID or category. I might do this in the future. For now, though, I need this particular feature to work based on the `post__classes` field. Figuring out how broad or granular to be when allowing overrides is something I need more time to think about.