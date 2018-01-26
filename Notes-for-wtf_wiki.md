# wtf.from_api

```javascript
wtf.from_api("<page's-name>", "<wiki-site-code>", function(markup){ 
               //markup is the raw contents of the wiki's page searched
               //call the function wtf.parse to parse the markup
               //it will return an obj that contain all the data from the page
	       var site_parsed = wtf.parse(markup);
});
```

### import wiki' sites code
* itwikiversity := wikiversity in italian
* enwikiversity := wikiversity in inglish
* itwiki        := wikipedia in italian
* enwiki        := wikipedia in english

all the other ids can be found [here](https://en.wikipedia.org/w/api.php?action=sitematrix&format=json) 