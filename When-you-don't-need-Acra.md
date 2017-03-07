There are many cases when certain security model is useless, futile or even downright risky. This page is a growing collection of such cases, at least the ones we can think of.

## When you don't need encryption? 

* When you don't have anything to protect. However, even leaking e-mail+password might be a risk for your users - if not in your site, then somewhere else (it is useful to keep in mind that people frequently reuse passwords).

## When you don't need Acra?

* When you trust your existing protection methods and consider them sufficient.
  * Especially if they are long-proven by industry and exactly fit your use case. 
* When you can't afford yourself performance penalties Acra imposes (but then you're not really using languages Acra supports for development anyway, do you?).

To be continued