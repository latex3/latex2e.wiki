This page will contain some chaotic notes on Babel.

On the road map:

* non-European numerals. The basic support is finished with 2 macros: \(language)digits{ and \(language)counter. Handling of numerals at the node level in luatex will follow shortly.
* Bidi in pdftex (which is, after all, the same as XeTeX) 
* Bidi layout (lists, footnotes, etc.). Very advanced in luatex, but there are still many things to be tested.

I hope by the middle of 2018 most of the basic work on complex scripts will be finished. Another task is refactoring (for example, many parts of the ini loader should be rewritten).

'''Notes on a new possible interface for selecting languages'''

I think it's time to revamp the babel interface to select languages. Currently there are 4 ways:

* \selectlanguage   (1)
* otherlanguage     (1)
* otherlanguage*    (2)
* \foreignlanguage  (2)

There is also an experimental \foreignlanguage* for a few lines of “reversed” text (R inside L or L inside R.)

There are two groups performing different tasks:
# set \language (ie, hyphenation patterns): -- 12
# set hyphenmins -- 12
# write the language to the aux files -- 1
# switch captions and date -- 1
# perform “extras” (ie, \extras... and \noextras) -- 12
# set the font, if \babelfont is used -- 12
# set the text direction -- 12
# set the par direction (and boxes in lua) -- 1
# ensure hmode (\foreignlanguage)

One of the things I'd like to do is decoupling the language in the babel sense from the language in the TeX sense.

To make clear this distinction, babel will introduce the concept of locale, which is universally used elsewhere.

So, 3 ways to select a language:

* \textlocale{lang}{text}. Ensures text mode. Bidi - only text dir.
* \begin{locale}{lang} ... \end{locale}. Just selects the language (also \locale{lang}, as command).
* \setlocale{lang} (or \selectlocale, I don’t mind). Only vmode. Bidi - par and text dir.
* There must be at least a further level: document (margins and the like) set directly by babel.

Dialects and variants are considered separate locales.

Well, this is the “public” interface, but what exactly do they do? Besides a default (maybe configurable) behaviour, we should be able the decide which features/elements should be selected/switched. This can be accomplished with an optional argument: 

* \textlocale[<options>]{lang}{text}
* \begin{locale}[options]{lang} 
* \setlocale[options]{lang}

I wouldn’t define language-specific macros like \textenglish, mainly because there isn't a single schema. Some people may prefer, say, \texten, \textengl, \textenUS, etc. However, babel could provide (as option) a few predefined schemas. 
It’s worth noting no language info is written to the index file. This is clearly an open problem.

These macros won’t be defined in monolingual documents (or will be dummy).


