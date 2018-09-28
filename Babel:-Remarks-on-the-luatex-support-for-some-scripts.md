**Note: these comments apply to luaotfload 2.8. Current version is 2.9 (2018 Sep 26).**

Complex scripts require not only babel but also fontspec, which in turn relies on luaotfload. Unfortunately, at the time of this writing, there are some issues with the latter. Here are some remarks based on TeXLive as of August 2018 follow:

### Arabic

Currently, luaotfload is buggy and Arabic is not supported out of the box. There is a partial fix here:

https://github.com/latex3/latex2e/blob/master/required/babel/samples/fixarabkerns.sty

And also work in progress here:

https://github.com/u-fischer/luaotfload/tree/dev-2.9

See also the package fontloader-luaotfload.

To apply the bidi algorithm to a form as similar as possible to the original text, the corresponding callback has higher priority than the font handler. So, the feature ‘anum’ might not work as expected, because the conversion is done _after_ the directions are set, and the directional behavior of 1 and ١ are different. Babel will provide a converter at the correct place.

### Hebrew

It works, except Niqqud marks, which sometimes are misplaced. (Interestingly, some fonts fail at this respect with xetex, too.)

### Devanagari

Most Devanagari fonts work, but you may need to set the OTF language to `deva` (default is `dev2`); see the manual and [this sample with Sanskrit](https://github.com/latex3/latex2e/blob/master/required/babel/samples/lua-sanskrit.tex)). Other Indic scripts, however, are still under development.

### Thai, Lao, Khmer

Thai works, too (there is a [sample](https://github.com/latex3/latex2e/blob/master/required/babel/samples/lua-thai.tex)), and Lao seems to work, but there are no patterns for the latter. Some quick patterns could help, with something similar to:
```
\babelprovide[import,hyphenrules=+]{lao}
\babelpatterns[lao]{1ດ 1ມ 1ແ 1ອ 1ງ 1ກ 1າ 1​ນ 1ກ 1ງ} % Random
```
Khemer doesn't work and clusters are rendered wrongly.

### CJK

Chinese, Japanese, Korean are supported by the font loader, but CJK texts are best set with a dedicated framework (CJK, luatexja, kotex...). However, for a few words in those scripts babel should be fine (justification is not yet implemented, so currently whole paragraphs in CJK are problematic).
