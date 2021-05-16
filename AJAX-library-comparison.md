Networking in JavaScript falls into 2 categories: AJAX (browser) and HTTP clients (server).
I've put together a list to help you pick the perfect JavaScript networking library for your project. Afterwards I'll suggest a library for a few specific scenarios.[origion url](https://www.javascriptstuff.com/ajax-libraries/)
XMLHttpRequest
Node HTTP
fetch()
fetch polyfill
node-fetch
isomorphic-fetch
superagent
axios
request
jQuery
reqwest

fetch() is the new standard. It's already supported in Chrome and Firefox - so if don't need IE or Safari support you can use it today without any library at all. I suggest you start here.

If you need support for more browsers I suggest GitHub's Fetch polyfill. You get to use the new standard now, and eventually you can delete the polyfill library when more browsers support Fetch.

If you're using node.js you can still use Fetch, but you need the node-fetch library.

If your code is universal there's a Fetch library for that too: isomorphic-fetch. It wraps both node-fetch and the Fetch polyfill.

If you are already using jQuery, just use $.get or $.ajax. No additional libraries needed, and you'll have good support in most browsers. Using the Fetch polyfill would add unnecessary k-weight to your code.