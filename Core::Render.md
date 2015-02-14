# Basic features

```Javascript

$e(TAG_NAME, attrs, target);

```

## Supported tags

#### Most of the HTML and SVG tags are supported, except for the following ones.

* Page level : html, script, link, title, style(use $rules() instead), iframe, head, body, meta
* Deprecated :   
  acronym, applet, basefont, big, center, dir, font, frame, frameset, noframes, strike, tt
* Uncommon : details-summary, dialog, bdi, command, menu, track, wbr, datalist
* Others : rp-rt-ruby, object-param, noscript,
* Duplicated : del->s, blockquote->q, ins->u
