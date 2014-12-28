# FAQs

## General FAQ

Feel free to add your questions and/or answers here.

* * *

Q: Why choose/abuse bitbucket?

A:

This is a temporary demo place since we've found enough people engaged. When more people show interests and contribute, we will move to more functional wiki system and a better domain.

But why choose bitbucket as a temporary place? The answer is:

- Based on Hg. 
- Free (as in free beer). 
- Instantly created. 
- Clean layout. 
- OpenID supported. 
- Stability. 

* * *

Q: I like mediawiki. Why don't you request a free wiki on wikia?

A: I did have requested. Unfortunately, there was no reply.

* * *

Q: Do we have a maillist or irc channel?

A: Not yet. If most of our members think we need one, we can create them on google group and freenode.

We can do discussions on the wiki directly or use bitbucket's issue tracking system for bug and suggestions.

* * *

Q: How to find the errata?

A: Usually you have the book at hand, just take a look at its ISBN number and type something like the following in the address bar of your browser:

```
http://bitbucket.org/weakish/errata/wiki/isbn/the-isbn-number
```

If you don't know the isbn, you may try you luck at Google:

```
site:bitbucket.org book title or author name
```

You can also clone this wiki and use hg grep to search.

# FAQ for contributors

Feel free to add your own questions and /or answers.

* * *

Q: Do I need to be a member to contribute?

A: You don't need to be a member of this repo to contribute. You only need to register at bitbucket and bitbucket supports login via OpenID. If you prefer to use hg to edit the wiki, please contact me.

* * *

Q: How to create a new errata page?

A: Type the url directly in the address bar in your web browser. Or create a new file, hg add and commit, if you have write access to the repo.

You should use ISBN number as page name. We prefer ISBN number, rather than book title, because errata pages are dependent on editions. (Also, there are completely different books sharing the same title. And ISBN is unique.)

* * *

Q: There are two forms of ISBN: ISBN-10 and ISBN-13. Which one should we choose?

A: The short answer is the one printed on the book.

The long answer is: both contributors and visitors have the book at hand. It's convenient for both contributors and visitors to use the one printed on the book. If we unify the format, say, always use ISBN-13. Then a contributor with a ISBN-10 only book will have to calculate the ISBN-13 number before create the page. Again, another reader of the same book have to calculate ISBN-13 number instead of just typing.

If both ISBN-13 and ISBN-10 are listed on the book, we use ISBN-13.

If you have got a book without a ISBN number (probably a very old one or a self-published one), please edit this page to submit a question, and let's discuss some workarounds.

* * *

Q: What's the format of the errata pages?

A: One wiki page for one book. A errata wiki page basically consist of the following information:

- Page heading (a h1 heading), same as the book title 
- meta information section 
- errata section 

Meta information section includes meta info of a book. You should provider alternative book title (optional), ISBN number again (for convenience, also in case you type the wrong ISBN as the page name. You can type in one format or two format as you like), author names, publisher and publish date. This information is very important, since users will search these items. Besides, you can provide additional information, like pages, price, a link to amazon.com, etc. The meta information section should be entitled as "Meta Info" (a h2 heading). And all items should be put within a table.

The errata section includes a link to the official errata page (if available) and user added errata information. Please note:

- Please sort errata by the page numbers they appear. Don't sort them in categories such as "misspelled", "grammar errors", "numerical errors", etc. They are not convenient for users. Just image you will read the first chapter of a book this night, and check our errata pages wiki in advance. If errata are sorted by page numbers, s/he just need to read the first few entities. However, if sorted in categories, s/he had to read the whole page through. 
- Please don't use too much formatting. Too much bold, italic, indenting, etc, just won't make eye-candy. It only makes dirty HTML code, which reutilize errata difficult. Try to keep page clean and simple. We should focus on content instead of formatting. 

These are only guidelines. You can use any format you like. **But please sort errata by the page number.**

* * *

Q: What's the wiki format rules?

A: Creole.

* * *

Q: What about copyright?

A: We use [Creative Commons Attribution 3.0 License](http://creativecommons.org/licenses/by/3.0/).

* * *

Q: What if I want to translate this wiki?

A: Currently this wiki is avaiable in English(default) and Chinese. Please translate them to your own language. See this [TranslatorsGuide](TranslatorsGuide).

* * *

This page is also available in the following languages:

[简体中文](FAQ%2Fzh_CN) [正體中文](FAQ%2Fzh_TW)

