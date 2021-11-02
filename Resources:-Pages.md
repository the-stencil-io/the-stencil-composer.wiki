Pages are Markdown files. They are named according to their content language, and contain only content written in that language. For example, a page named `en.md` contains English language content.  

The basic rule is this: 1 page == 1 locale. You can have as many pages per Article as you wish, depending on how many languages you need to represent, but currently, there can only be ONE page per Article of the same locale. 

Because a Page corresponds directly to a locale, Pages cannot exist if the desired locale doesn't exist. This means that, if you want a page in a language you haven't added yet, you'll need to add that locale first, and only then start creating pages that use it.

A Page **must** have at least 1 Markdown Level 1 Header. The first occurrence of a Level 1 Header within a Page will provide the localised name for the Article that the end user sees in your content portal's Topic menu.

A Page does not have a customisable name. The name of a page is always the [two-letter language code](https://en.wikipedia.org/wiki/ISO_639-1) corresponding to its content language, followed by `.md` file extension. For example, `sv.md` is a Swedish-language Markdown page.

A Page is specific to an Article, and it cannot exist outside of an Article. 

In summary, before creating a page, you need to keep three things in mind:

* The Article in which the page will "live" must already exist
* The locale for the Page's content must already exist
* The Page must include a Markdown level 1 Header, which will appear as a Topic in your portal's Topic menu.
