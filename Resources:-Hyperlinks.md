## Hyperlinks consist of three types

**Internal**: These links connect users to pages under the domain that your organisation owns. For example, if your domain is `www.acme.com`, an internal link will link to pages under this domain such as `www.acme.com/services` or `www.acme.com/login`.  

**External**: These links connect users to pages in domains that you don't own. Perhaps you want to send your users to `www.wikipedia.com` to learn more about a topic. This is what an External link is for.

**Phone**: This type of link allows you to list your contact phone numbers on your service portal.

---
## Hyperlinks have the following properties:

* Locale  
* Locale Label  
* Value
* Type  
* Article associations  

**Locale**: This is a two-letter language code specifying which language this link is associated with.  
**Locale Label**: This is the text-based "description" that a link has. This is what the user sees on the service portal side.   
**Value**: This is the url of the link. (www.myPage.com)  

Example: You want a link to Wikipedia to appear, with an English language description, on your portal.  

1. Assign a Locale: You create a new link. You give it one locale: `en`. This means that this link will be displayed only for English language pages.  
2. Assign a Locale Label: Now, your users need some descriptive text so they know what they are clicking on. You give your link this Locale Label: `Click here to visit Wikipedia`.
3. Assign a value for your English language link so that clicking it will actually go somewhere: `www.wikipedia.com/en`

**Type**: Internal, External, or Phone  
**Article associations:** Select which articles you want this link associated with. You can select one, many, or all articles.  

The link will appear on the service portal ONLY IF the following are true:
1. The link has at least ONE locale value (`en`, `fi`, etc.)
2. The Article has a page with the same locale as the link 

Basically, the locale creates the bridge between the Article and the Link. If the bridge doesn't exist, they cannot be connected.

Example situation: 

You have an article: `100_Housing`.  This Article has two Pages: `en.md` and `sv.md`. You create a link and set its locale to `en`. You then associate this link with your Article `100_Housing`. On the service portal side, your link will appear ONLY on your English-language (`en.md`) page, even though it was applied to the entire Article. If you want this link to appear on your Swedish language page (`sv.md`), you can give the link this additional locale and an appropriate Locale Label.

## DELETING hyperlinks globally or REMOVING hyperlinks from an Article
Hyperlinks can be **REMOVED** from an Article or **DELETED** permanently from the site content:  
* Removing the hyperlink from an Article will remove its association to that Article and all its pages, but it still will remain in the site data.
* Deleting the hyperlink will remove it completely from the application, and all associations with articles / pages will be removed.

To **REMOVE** a hyperlink from an Article:
* Select an Article in the Explorer
* Expand the Links option
* Select the Hyperlink you want to edit from the available options
* Open the Edit Link dialog and remove the article from the "Select Article" dropdown.

To **DELETE** a hyperlink from the site content:
* Navigate to the "LINKS" section of the explorer via the explorer tabs at the top.
* Select a link, then choose OPTIONS -> DELETE LINK

<img width="442" alt="Screenshot 2024-05-19 at 09 31 28" src="https://github.com/the-stencil-io/the-stencil-composer/assets/47987958/6807913a-e089-44af-b754-ef1222580871">

---

## Important notes

Once a link has been created, it is available globally throughout the application.
 
If you don't want a certain link to appear on a page anymore, you can REMOVE a link's association with an Article at any time without deleting the link from the application. 

If you want to DELETE a link, it is deleted globally from the application.