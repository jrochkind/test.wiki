'Headings browse' is very much like facets, but with a couple problems. 

1. We need to display a facet list sorted by something _other_ than string representation byte order, which is all facet.sort can do.  We need to sort case-insensitively, and perhaps normalizing non-ascii too, etc. 
2. We need to be able to _filter_ the facets using a string that filters case-insensitively and also normalizing/flattening UTF-8 too. facet.prefix only does exact byte match. It _is_ acceptable if our filter has to be 'starts with', although it would be even more wonderful if it could be 'anywhere in facet value', but let's ignore that for now, because 'starts with' is minimally sufficient. 


So here's my idea. Let's see we have a facet value "López, José". 

We want it to wind up in the _index_ as instead:

      "lopez, jose$$$López, José"

Still a single-term so facetting works, but we've first analyzed it, but then stuck the original un-analyzed version on the end after a seperator.  

Now, when we display facet values with facet.sort, it will _sort_ at 'lopez, jose', but the client software can _display_ the part after the $$$ seperator. In fact, instead of using $$$ as seperator, we'd want something with a very low byte representation, to make sure "lopez, jose$$$" sorted before "lopez, jose" followed by anything but the $$$ seperator. 

Problem is there's no way easy way to get this into the index, there's no way to write an analyzer that says "apply this analysis to the term, but then stick the original term on the end after a seperator."

If we were able to do this, then we're half way to getting our case-insensitive/normalized facet.prefixto work too. 

When a user enters a filter `Lopez, Jose` or `López, José`, or `lopez, jose`, we need all of them to end up doing a `facet.prefix=lopez, jose`.  To make that happen, we need some way to do a `facet.prefix` where it actually puts the prefix query value through analysis before applying it to the index.  And if we could do that too, we're pretty golden. 



It occurs to me that we _could_ do all this client-side instead, at both index time and query time. It would be a lot more convenient to do it inside Solr, to take advantage of Solr analysis, and because our indexing and querying are in different software/languages, and if we applied the normalization client side we'd need to make sure both matched perfectly. 