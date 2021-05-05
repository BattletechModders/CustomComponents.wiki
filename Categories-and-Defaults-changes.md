Categories and Defaults handling changed alot in v2.0. There are "shortlist" of changes to adapt old category and defaults files

# Category Custom
* Have one new parameter - "Weight" (default 1) which can be used to override "size" of item in category (for example if category accept 3 items in location it can be three items with Weight=1 or one item with Weight=3 or combination of two items with Weight=2 and Weight=1
* Parameter "Tag" have default value `"*"` which ignored in AllowMixTags=false categories(i.e. such category will Accept "Tag1" and `"*"` or "Tag2" and `"*"` combinations but not "Tag1" and "Tag2")
so all variants of category custom will look like
```
"Category" : [ 
  { "CategoryID" : "c1" },
  { "CategoryID" : "c2", "Tag" : "tag1" }
  { "CategoryID" : "c3", "Weight" : 2 }
  { "CategoryID" : "c4", "Weight" : 2, "Tag" : "ctag1" }
]
```