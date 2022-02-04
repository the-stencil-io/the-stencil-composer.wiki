Articles can be thought of as containers for grouping related elements. An Article is the main "hub" which connects pages(localised content), links, and workflows. 

Articles have the following:
* Technical name
* Localised name
* Order number
* Pages
* Hyperlinks
* Workflows (Services)

---

**Technical name**: This is simply an technical ID that you can assign. It can be named whatever you want and has no bearing on how this article or its pages/resources appear on the service portal side. 

**Localised name**: This is where an Article becomes a "Topic" on your portal side. An article gets its localised name from its pages. Specifically, it gets its localised name from the FIRST Markdown Level 1 Heading that appears in your pages.

**Order number**: a three-digit number that you assign to an article. This number determines the order it is displayed in your service portal topic menu. Take this example of two articles:

`100_our-services`  
`550_contact-us`

The first article, 'our services' will appear above the second article, 'contact us' on the portal topic menu, because its order number is lower.

In the case that no number is provided, articles will be ordered alphabetically by technical name.

**Pages**: A page is your translated content. The most important element of a page is its first Markdown level 1 heading.  An article will not appear as a Topic on your Service Portal if has no pages inside of it. An article's name will appear as its technical name on the Service portal side if its pages do not have a level 1 Heading from which it can get its user-friendly name.

**Hyperlinks and Services**: These are purely optional. 

---

**Important notes**

Articles can be nested up to **two** levels. This means you can have one Parent Article and its Child Article.  Here is an example of a nested Article:

`150_Construction/100_Building_Permits`

Article display names on the end-user side are taken from the first Markdown Level 1 Header in each Page. 
