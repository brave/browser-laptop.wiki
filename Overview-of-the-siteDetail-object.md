## Overview

Bookmarks, bookmark folders, history, and pinned tabs are all the same object, a `siteDetail`.

## Types of siteDetail

There are two types of siteDetail: the `oldSiteDetail` and the `newSiteDetail`. The old site details are the ones which are already contained inside the sites list, whereas the new site detail is the object which was passed in.

The reason we need it is because when you move an object (folder to folder), it will have already existed in the list. If we don’t choose to preserve some of the old details, it will be lost during a move.

The new site details is always passed in to addSites: 

```
addSite = function (sites, siteDetail, tag, originalSiteDetail)
```

The old site detail can be either `originalSiteDetail` (if present) OR an entry within sites where the `getSiteIndex` method returns a real index (rather than -1)


## DNA of a siteDetail

SiteDetail is made up of:

* `title` the page title, as set by the web page (not editable)
* `customTitle` folder name or name given by user
* `location` the URL; used for all except folders
* `folderId` only used for folders
* `favicon` the URL for the favicon
* `parentFolderId` ID of what folder it's in; if in the bookmarks toolbar root it's 0. If in "other bookmarks", it's -1; otherwise ID of folder
* `lastAccessedTime` last time site was visited
* `count` number of times this site has been visited
* `tags` this is an array, which is initially empty. The tag is like "bookmark" for bookmark, "bookmark_folder" for BM folder, "pinned" for a pinned tab, and empty for history.

## Notes about usage:

### For pages

When a page is visited, the `lastAccessedTime` is updated. This is the "history". There's only one entry, so unfortunately, visiting a URL will remove the last visit since it'll update the timestamp with the current visit.

### For bookmarks

When a bookmark is added, a bookmark tag is added. If you add a bookmark for the first time, it’s already in sites actually because you’ve visited it, so a `newSiteDetail` object replaces the `oldSiteDetail` object.


### For pinned Tabs

When page is pinned, the pinned tag is added

### For History

A given URL can only ever have 1 history item. The appearance of more is likely because of visiting different URL fragments. For example:

1. https://brave.com/
2. https://brave.com/#faster
3. https://brave.com/#safer
4. https://brave.com/#devs

These technically make the same HTTPS request but differ because of the hash (and the fragment that follows it). These will jump you to an anchor tag (and in certain frameworks are sometimes used for routing). The above example would count as 4 entries. However, if you have brave.com bookmarked and you visit it once today and once tomorrow, you'll only see the one for today.