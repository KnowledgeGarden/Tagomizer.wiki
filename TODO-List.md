Tagomizer is crafted directly from TQPortal. There are several code projects left before it has the look and feel anticipated for Tagomizer.

To date, 20150421, the project boots against ElasticSearch just as did TQPortal. It has its brand changed from TQPortal to Tagomizer, and minor changes to the landing page have been _sketched_in code.
## UI
The current bookmark application will work, but it is configured to allow annotations; Tagomizer does not collect annotations; rather, it must allow for selection of tags. This means:
* Bookmark App's View must be modified to:
  * Reflect a page URL and title
  * Reflect tags already chosen for that page
  * Present the tag vocabularies in a navigable way (possibly choice of several ways)
  * Provide means to make multiple selections before saving

The TQPortal way to navigate Tags is an index page. That is just one of many possible ways. This means:
* Tag navigation needs:
  * Modify tag lists to select among sorts, e.g. alphabetical, popularity
  * Create tag cloud navigation
  * Create a tag social network (graphical) view which displays bookmark tag sharing
  * Create a Vocabulary Tree which enables tags to be located by vocabulary, then sorted alphabetically
  * Create a drill-down interface which starts with Vocabulary, then select any chosen tag to see which tags is is shared with, then to choose one of them, each view showing documents associated with the current conjoined selections

## Mobile
Everything we do must support Mobile. Open issues for Mobile include:
* Browser-only support
  * How does one enable a _bookmarklet_in a mobile browser?
* Mobile native apps
  * HTML/Javascript ?
  * Java ?
  * Other? (Unity....)