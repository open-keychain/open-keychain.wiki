the information on this page is outdated
==

We start with the basic key listing, it’s got a new tab ”Trust this key?”  Of course it could be just another action under Actions, not sure which is better.

![](http://www.tbray.org/tmp/okc-kb-ux/Screenshot_2014-10-23-15-49-22.png)

If you try “Trust this key?” on a revoked/expired key, you get this.

![](http://www.tbray.org/tmp/okc-kb-ux/Screenshot_2014-10-23-15-49-44.png)

If there’s a private key, the message is “This is one of your keys!”  

Suppose you have an ordinary key and press “Start Search”; you get this:

![](http://www.tbray.org/tmp/okc-kb-ux/Screenshot_2014-10-30-11-31-35.png)

So, issues:

1. Is this the right place in the app to put this stuff?
2. This is constructed with a WebView. It produces the exact behavior required, has no sophisticated formatting: ul, li, p, a are the only tags.  It’s safe - I reject any display links that aren’t http: or https:, javascript is disabled, and for the verify links I use links beginning https://checkproof.sufficientlysecure.org and the WebViewClient steals those to construct verify screens.
3. It would be quite straightforward to add WoT signatures to the evidence page readout.
