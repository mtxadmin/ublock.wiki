
- Writing Adblock Plus filters:<br>
https://adblockplus.org/en/filters <br>
Describes older syntax, but all things are still actual for uBlock Origin.

- The same manual, extended version:<br>
https://help.eyeo.com/en/adblockplus/how-to-write-filters

- uBlock Origin manual:<br>
https://github.com/gorhill/uBlock/wiki/Procedural-cosmetic-filters<br>
https://github.com/gorhill/uBlock/wiki/Static-filter-syntax<br>
https://github.com/gorhill/uBlock/wiki/Inline-script-tag-filtering

- List of uBlock Origin scriptlets:<br>
https://github.com/gorhill/uBlock/wiki/Resources-Library

- Yet another manual:<br>
https://github.com/DandelionSprout/adfilt/blob/master/Wiki/SyntaxMeaningsThatAreActuallyHumanReadable.md

- Russian version:<br>
https://adguard.com/kb/ru/general/ad-filtering/create-own-filters/

- Syntax quirks:<br>
https://github.com/gorhill/uBlock/wiki/Syntax-quirks<br>
https://github.com/uBlockOrigin/uBlock-issues/wiki/Filter-performance

<br>Examples:

All elements after ##.wrapper-content-main > h2 (but not text):<br>
##.wrapper-content-main > h2 ~ *<br>
##.wrapper-content-main > h2 + *

<br>Shadow root issue:<br>
https://github.com/uBlockOrigin/uBlock-issues/issues/803

Matches-css with regexps (from gorhill [wiki](https://github.com/gorhill/uBlock/wiki/Procedural-cosmetic-filters)):<br>
facet.wp.pl##div[class^="_"]:matches-css(background-image: /^url\("data:image/png;base64,/)

https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#permissions

||example.com$replace=/bad/good/

Some xpath good examples (for [:xpath(arg)](https://github.com/gorhill/uBlock/wiki/Procedural-cosmetic-filters#subjectxpatharg)):<br>
https://devhints.io/xpath
