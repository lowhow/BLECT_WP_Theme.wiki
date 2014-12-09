# Shortcode list
* [\[fw-adsize\]](#fw-adsize)

---

# [fw-adsize]
**Example usage**

To display ad size 336x200

    [fw-adsize size="336x200"]

To display ad size 336x200 with name attribute

    [fw-adsize name="large medium"]

### Properties
### `size='300x250'` _(recommended)_

Specify ad size: **width by height** = '300x250'. If `size` is specified, `name` will be ignored.

### `name=''` _(optional)_

Use ad size name. If `size` is specified, `name` will be ignored. Accepted values:
* `'medium rectangle'` 300x250
* `'large rectangle'` 336x280
* `'square'` 250x250
* `'leaderboard'` 728x90
* `'banner'` 468x60
* `'wide skyscraper'` 160x600
* `'half page'` 300x600
* `'large mobile banner'` 320x100
* `'mobile leaderboard'` 320x50

### `text='Adverstisement'` _(optional)_

text to include in ad.

### `bg_color='fce197'` _(optional)_

Accepts hex code without '#'.

### `text_color='ea7b82'` _(optional)_

Accepts hex code without '#'.