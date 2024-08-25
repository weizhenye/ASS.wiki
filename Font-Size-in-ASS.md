`Fontsize` or `\fs` in ASS is not same as `font-size` in CSS, see:

https://github.com/libass/libass/issues/644#issuecomment-1228412302

https://github.com/libass/libass/issues/668#issuecomment-1364554011

There are some [line metrics](https://silnrsi.github.io/FDBP/en-US/Line_Metrics.html#internal-font-line-spacing-settings) in OpenType, using [Font Inspector](https://opentype.js.org/font-inspector.html) we can get metrics of [Roboto](https://fonts.google.com/specimen/Roboto):
* head
	* unitsPerEm: 2048
* hhea
	* Ascender: 1900
	* Descender: -500
	* LineGap: 0
* OS/2
	* sTypoAscender: 1536
	* sTypoDescender: -512
	* sTypoLineGap: 102
	* usWinAscent: 1946
	* usWinDescent: 512

If we set `font-family: Roboto; font-size: 2048px; line-height: normal;`, we'll get `el.clientHeight === 2400` in macOS and `el.clientHeight === 2458` in Windows.

It seems `line-height: normal;` means `hhea.Ascender + -hhea.Descender + hhea.LineGap` in macOS and `os2.usWinAscent + os2.usWinDescent` in Windows, which can be verified by adjusting [`ascent-override`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/ascent-override), [`descent-override`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/descent-override), [`line-gap-override`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/line-gap-override) to 0%. [More info here](https://github.com/w3c/csswg-drafts/issues/2228#issuecomment-631657902).

ASS uses `os2.usWinAscent + os2.usWinDescent` for `\fs`, so we can get the formula `fontSizeInCSS = fontSizeInASS / (usWinAscent + usWinDescent) * unitsPerEm`. We can't get the accurate values of `usWin*`, but we can get the ratio of `unitsPerEm / (usWinAscent + usWinDescent)` by set `font-size: 2048px; line-height: normal;` and get the `clientHeight`, and finally get the formula `fontSizeInCSS = fontSizeInASS / clientHeightWhenFontSizeEquals2048 * 2048`.

However it seems we have no way to get `usWin*` or `unitsPerEm` in macOS, [`text-box-edge`](https://drafts.csswg.org/css-inline/#text-edges) uses [`sTypo*`](https://drafts.csswg.org/css-inline/#ascent-descent), it doesn't help.

For most fonts, maybe, `usWinAscent + usWinDescent` approximately equals `hhea.Ascender + -hhea.Descender + hhea.LineGap`, so the result is an approximation.

---

Update:

I found there are [fontBoundingBoxAscent](https://developer.mozilla.org/en-US/docs/Web/API/TextMetrics/fontBoundingBoxAscent) and [fontBoundingBoxDescent](https://developer.mozilla.org/en-US/docs/Web/API/TextMetrics/fontBoundingBoxDescent) in `TextMetrics`, which can simplify the calculation, but it's still not `usWin*` in macOS.