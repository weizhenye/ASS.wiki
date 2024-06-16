`Fontsize` or `\fs` in ASS is not same as `font-size` in CSS, see:
https://github.com/libass/libass/issues/644#issuecomment-1228412302
https://github.com/libass/libass/issues/668#issuecomment-1364554011

There are some [line metrics](https://silnrsi.github.io/FDBP/en-US/Line_Metrics.html#internal-font-line-spacing-settings) in OpenType, using [ttfdump](https://everythingfonts.com/ttfdump) we can get metrics of [Roboto](https://fonts.google.com/specimen/Roboto):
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

If we set `font-family: Roboto; font-size: 2048px; line-height: normal;`, we'll get `el.clientHeight === 2400`.

It seems `line-height: normal;` means `hhea.Ascender + -hhea.Descender + hhea.LineGap`, which can be verified by adjusting [`ascent-override`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/ascent-override), [`descent-override`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/descent-override), [`line-gap-override`](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/line-gap-override) to 0%.

ASS uses `os2.usWinAscent + os2.usWinDescent` for `\fs`, so we can get the formula `fontSizeInCSS = fontSizeInASS / (usWinAscent + usWinDescent) * unitsPerEm`.

However it seems we have no way to get `usWin*` or `unitsPerEm` by CSS, [`text-box-edge`](https://drafts.csswg.org/css-inline/#text-edges) uses [`sTypo*`](https://drafts.csswg.org/css-inline/#ascent-descent), it still doesn't help.

For most fonts, maybe, `usWinAscent + usWinDescent` approximately equals `hhea.Ascender + -hhea.Descender + hhea.LineGap`, so in ASS.js, we can set `font-size: 2048px; line-height: normal;` to get the `clientHeight`, then use `fontSizeInASS / clientHeight * 2048` to get the approximation.
