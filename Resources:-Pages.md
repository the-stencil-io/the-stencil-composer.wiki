## What are Pages? 

Pages are where your content lives. To understand pages, it is important to understand what Pages really are.

1. Pages are Markdown files.
2. Pages have specific names which you cannot change or customize. These names tell you what language this Page's content is in.

## What is Markdown?

Markdown is simply a text-based way to add formatting to a document. Everyone is familiar with document editing with Microsoft Word or Google Docs. If you want to make text bold, you highlight your desired text and click the "B" button. If you want to make a bulleted list, you select the "bulleted list" icon, and a nice bullet point is inserted for you. Markdown can do all of that, too, except you don't need icons or buttons.

In Markdown, if you want to make text bold, you simply surround it with a double asterisk. For example, I want to make this text bold:  `**BOLD**`. Using two asterisks makes my text look like this: **BOLD**.

Also, if I want to make a bulleted list, I simply use ONE asterisk before my list items.

`* Item 1`  
`* Item 2`  
`* Item 3`  

Becomes the following:

* Item 1
* Item 2
* Item 3

For more information and examples of other things you can do with Markdown, [check out the guide here](https://www.markdownguide.org/basic-syntax/).

## How do I name my pages?

The good news is that you don't have to name your pages--the system names them automatically based on your locales that you've created. For example, if you've created a locale called `fi`, which is the Finnish language, whenever you create a new page, you can select `fi` from the possible page languages you can create. You cannot rename them. Why not?

This is because Pages are named according to their content language. This is done with two-letter language codes, followed by the `.md` file extension. Two-letter language codes are used to identify the language of the content within a file. [More information here](https://www.sitepoint.com/iso-2-letter-language-codes/)

For example, a page named `en.md` contains English language content, and the `.md` tells that it is a Markdown file.  

The basic rule is this: 1 page == 1 locale. You can have as many Pages per Article as you wish, depending on how many languages you need to represent, but currently, there can only be ONE page per Article of the same locale. 

## What is the most important Page element?

All Pages MUST have a Markdown Level 1 Heading! A Level 1 Heading is created by ONE hashtag, a space, and then the heading name. For example:

`# I am a level 1 Heading`

becomes

# I am a level 1 Heading

Why is this important? Level 1 Headings are the connection between your Articles (on the Stencil side) and your Topic names (on the service portal side). The text in your Page's first Level 1 Heading will be your Topic name in your Topic menu on the service portal.

If your page does not include a level 1 Heading, or the Heading is improperly formatted, your Topic name will render as the Article's order number, followed by its technical name.

[For more information, check out the FAQ](https://github.com/the-stencil-io/the-stencil-composer/wiki/FAQ:-Frequently-asked-questions#why-is-my-topic-name-in-the-service-portal-appearing-incorrectly-thats-not-how-i-named-it)

---

## Important notes

* Pages contain ONLY content written in the language of their file name.   

* Because a Page corresponds directly to a locale, Pages cannot exist if the desired locale doesn't exist. This means that, if you want a page in a language you haven't added to your site content yet, you'll need to add that locale first, and only then start creating pages that use it.

* A Page **must** have at least 1 Markdown Level 1 Heading. The first occurrence of a Level 1 Heading within a Page will provide the localised name for the Article that the end user sees in your service portal's Topic menu.

* A Page is specific to an Article, and it cannot exist outside of an Article. 

---

## Summary 

Before creating a page, you need to keep three things in mind:

* The Article in which the page will "live" must already exist
* The locale for the Page's content must already exist
* The Page must include a Markdown level 1 Header, which will appear as a Topic in your portal's Topic menu.
