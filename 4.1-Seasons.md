# How access to the Season and its information?
## Access to one or multiple Season
```php
// First get a show.
$show = $server->getLibrary()->getSection('TV Shows')->get('Breaking Bad');

$show->getSeasons(); // Get all seasons
$show->getSeason(1);
$show->getSeason('Season 1');
$show->getSeason('/library/metadata/3112');
```
## Access to Season information
```php
$season = $server->getLibrary()->getSection('TV Shows')->get('Breaking Bad')->getSeason(1);

$season->getParentRatingKey();
$season->getParentKey();
$season->getParentTitle();
$season->getParentIndex();
$season->getParentThumb();
$season->getArt();
$season->getLeafCount();
$season->getViewedLeafCount();
$season->getLibrarySectionId();
$season->getRatingKey();
$season->getKey();
$season->getType();
$season->getTitle();
$season->getIndex();
$season->getThumb();
$season->getAddedAt();
$season->getUpdatedAt();
```