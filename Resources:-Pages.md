## Pages are where your content lives. To understand pages, it is important to understand what Pages really are.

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


They are named according to their content language with two-letter language code, followed by the `.md` file extension.  For example, a page named `en.md` contains English language content.  

Two-letter language codes are used to identify the language of the content within a file. More information here

Pages contain ONLY content written in the language of their file name.   

The basic rule is this: 1 page == 1 locale. You can have as many pages per Article as you wish, depending on how many languages you need to represent, but currently, there can only be ONE page per Article of the same locale. 

Because a Page corresponds directly to a locale, Pages cannot exist if the desired locale doesn't exist. This means that, if you want a page in a language you haven't added yet, you'll need to add that locale first, and only then start creating pages that use it.

A Page **must** have at least 1 Markdown Level 1 Header. The first occurrence of a Level 1 Header within a Page will provide the localised name for the Article that the end user sees in your content portal's Topic menu.

A Page does not have a customisable name. The name of a page is always the [two-letter language code](https://en.wikipedia.org/wiki/ISO_639-1) corresponding to its content language, followed by `.md` file extension. For example, `sv.md` is a Swedish-language Markdown page.

A Page is specific to an Article, and it cannot exist outside of an Article. 

In summary, before creating a page, you need to keep three things in mind:

* The Article in which the page will "live" must already exist
* The locale for the Page's content must already exist
* The Page must include a Markdown level 1 Header, which will appear as a Topic in your portal's Topic menu.
