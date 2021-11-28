Articles can be thought of as containers for grouping related elements. An Article is the main "hub" which connects pages(localised content), links, and workflows. 

Articles have the following:
* Technical name
* Localised name
* Order number
* Pages
* Hyperlinks
* Workflows (Services)

---

**Technical name**: This is simply an identifier that you can assign. It can be named whatever you want and has no bearing on how this article or its pages/resources appear on the service portal side. 

**Localised name**: This is where an Article becomes a "Topic" on your portal side. An article gets its localised name from its pages. Specifically, it gets its localised name from the FIRST Markdown Level 1 Heading that appears in your pages.

**Order number**: a three-digit number that you assign to an article. This number determines the order it is displayed in your service portal topic menu. Take this example of two articles:

`100_our-services`  
`550_contact-us`

The first article, 'our services' will appear above the second article, 'contact us' on the portal topic menu, because its order number is lower.

An Article **must** have a name (customisable) and at least one page. This name is purely technical and does not appear on the end-user side.  Articles without any pages will not be rendered on the end-user UI.


Example of an Article with name and order number: `100_Housing`

An Article **may** have Links and Workflows associated with it, but this is not required.

Articles can be nested up to **two** levels. This means you can have one Parent Article and its Child Article.  Here is an example of a nested Article:

`150_Construction/100_Building_Permits`

Article display names on the end-user side are taken from the first Markdown Level 1 Header in each Page. 


Here is an example situation: You have an Article with two Pages: `en.md` and `et.md`. You want this article to appear to end-users with the name "Animals", but you want to be sure that, if a user has selected the Estonian language, the Estonian word appears instead of English. To do this, you simply give each Page a Level 1 Header with the appropriate name, and the system picks it up.

en.md

```markdown

# Animals

```

et.md

```markdown

# Loomad

```

