Statement of requirements

* Create a web crawler
* Give it a starting url, e.g. http://whatever.com
* Visit all pages in the domain (subdomains?)
* Do not follow (but do list) links to external sites
* Output: Simple structured site map
  * does not need to be a traditional XML sitemap (but check what that would be?)
  * some output that reflects what crawler has discovered 
    * showing links to other pages in same domain
    * links to external urls
    * links to static content such as images for each respective page
      * (to me this implies configuration to categorize types of links to lump together)
      * (what should we do about discovered links that are not http format)
      * (what do we do about links whose execution may not be idempotent?
* It must have a README.md file explaining 
  * how to build and run solution
  * reasoning and description of some of the tradeoffs made
  * Give a list of possible areas of expansion if there were more time to work on it
* Post the solution on github
  * it should have a commit history (maybe show them ticket numbers for specific issues?)


