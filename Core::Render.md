# Basic features

```Javascript

$e(TAG_NAME, attrs, target);

```

## Supported tags

#### Most of the HTML and SVG tags are supported, except for the following ones.

* NOT IN USE : html, script, link, iframe, head, body, meta
* NOT IN USE (Deprecated) :   
  "acronym","applet","basefont","big","center","dir","font","frame","frameset","noframes","strike","tt"
* NOT IN USE (uncommon) : details-summary, dialog, bdi, command, menu, track, wbr, datalist
* NOT IN USE (Others) : rp-rt-ruby, object-param, noscript,

* NOT IN USE (Duplicated) : del->s, blockquote->q, ins->u

Override : "select"(with TODO:"optgroup","option") -> use $select() instead
Override : "title" -> use $ui.title(str) instead
Override : "style" -> use $rules(rules, target) instead

TODO datalist -> for safari 