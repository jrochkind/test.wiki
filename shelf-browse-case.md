note that library call numbers are weird. They have a definite sort order, but in their native representation not actually sortable by string-byte-order. But we're going to ignore that for now, and just pretend that call numbers are integers. If we didn't pretend that.... it might actually change the solution, but to begin with it's too confusing, we'll pretend call numbers are integers. 

##  sample data

    ID       Title        LibraryLocation         Call Number (multi-value!)
    34987    Cats         Main                    100, 989
    90789    Dogs         ScienceLib              101
    23232    Zebras       Main                    102, 434
    ...........
    323232   Whales       Main                    200
    # note there is no CallNumber 201
    343434   Dolphins     ScienceLib              202

    Assume there are hundreds of thousands of these. 

What we want to do is "virtual shelf browse".  Look through all the books we have (or ideally all the books in a particular fq-constrained subset, like by LibraryLocation), in order of CallNumber. 

Now, if the CallNumbers weren't multi-valued, we _could_ simply ask solr for &q=*:*&sort=CallNumber&fq=LibraryLocation:Main. 

And get a list of books ordered by CallNumber. 

There are two problems. 

First, call numbers are multi-valued, and we can't sort. But let's ignore that for the moment and pretend it's a single valued field. 

Still, this approach above makes us start at the _beginning_ of the list. We can jump into the middle with Solr &start, but only if we know exactly what index/offset to use.  In actual use case, we don't. Instead we know that we want to start at, say, CallNumber:200.  But we can't just add on a q/fq constraint CallNumber:200, because we want to _start_ there, but we want to be able to page forward _and_ back as much as we want. 

So, if CallNumbers were single-valued, one idea I had was a custom query component that would do something like this:

    &fq=LibraryLocation:main&sort=CallNumber&i.query=CallNumber:200

The 'result set' would be the entire &fq=LibraryLocation result set, but the custom component would do a binary search through that result set to find the first record with CallNumber:200, and in the response say "Oh, that's at offset/index 6000, if you ask for &fq=LibraryLocation&sort=CallNumber&start=6000, then you'll be at the first record with CallNumber:200".  And then the client can easily page forward or back from 6000 however it wants, by using &rows and &start as usual. 

It needs to also work if you ask for a CallNumber that isn't actually there. 

    &fq=LibraryLocation:main&sort=CallNumber&i.query=CallNumber:201

There is no 201, but it eneeds to still say "There's no term in result set at 201 in CallNumber, but after our failed binary search, the _next_ term in sequence _closest_ to 201 is at index/offset 7000, so ask for &start=7000 to get there. 

I suspect that this kind of custom query component is feasible.... *if CallNumber were really single-valued*.  But sadly it is not, it's multi-valued.  So forget this idea; perhaps we have to use something involving facets after all, even though in the end we'll have to fetch the actual records, and be able to page through them N records at a time, somehow. It's tricky. Alas. 

Naomi's approach uses the Terms component to deal with this, because you can get a complete list of Terms even for a multi-valued field. She has to jump through some hoops and do some hacky things to be able to page forward _and_ back (infinitely, through entire list of Terms) from a known starting point. But it does work whether the known starting point is actually in the index, or if instead you ask for 200 but 201 is closest. But using Terms component, you can only look at your entire index, there's no way to apply an 'fq' filter is also a big disadvantage. You could "pre-compute" various fixed filters in different Solr fields at index time, I suppose. 
