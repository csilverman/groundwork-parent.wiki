## Actions

### `gwp__headerblock_open`

If the `POST__GROUP_TITLE_AND_META` cfg is set, this does something right after the opening `post__headerblock` tag.

### `gwp__headerblock_close`

If the `POST__GROUP_TITLE_AND_META` cfg is set, this does something right before the closing `post__headerblock` tag.

### `postMeta__inner_start`
*Where*: _/inc/post-meta.php_

Does something right before the first postmeta item. If `POST__GROUP_METADATA` is `true`, this will be grouped with the other postmeta items.

### `postMeta__inner_end`
*Where*: _/inc/post-meta.php_

Does something right after the first postmeta item. If `POST__GROUP_METADATA` is `true`, this will be grouped with the other postmeta items.