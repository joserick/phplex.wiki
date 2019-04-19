
# How access to the Shows and its information?
## Access to multiple Shows
You can access to multiples moves of different forms since those that unwatched, by year, by content rating, etc; Of course, all this from the select section of type show.
```php
// First get a section of type show.
$section = $server->getLibrary()->getSection('TV Shows');

// Get a shows from section.
$section->getAll();                    // Get all shows from section.
$section->getUnwatched();              // Get all shows from section.
$section->getRecentlyViewed();         // Get shows recently viewed.
$section->getByGenre(147);             // Get shows by genre key.
$section->getByYear(1983);             // Get shows released in 1983.
$section->getByCollection(1247);       // Get shows by collections
$section->getByFirstCharacter('Q');    // Get shows that start with the letter 'Q'.
$section->getByContentRating('TV-MA'); // Get shows by 'TV-MA' content rating.

// You can also get shows use the plex search engine.
$section->search('Breaking Bad');
```
### Access to one Show
For get a show in specific there is 3 forms:
```php
// First get a section of type show.
$section = $server->getLibrary()->getSection('Cartoons');

$section->get(46585); // Get show by key (id).
$section->get('The Simpsons'); // Get show by exact title.
$section->get('/library/metadata/46585'); // Get show by API URL.
```
### Access to recently Episodes  form section of type show
```php
// Lists of recently episodes
$section->getRecentlyAiredEpisodes();  // Get recently released episodes.
$section->getRecentlyAddedEpisodes();  // Get recently added episodes.
$section->getRecentlyViewedEpisodes(); // Get recently viewed episodes.
$section->getOnDeckEpisodes();         // Get episodes on deck.
```
### Access to a specific Episode form section of type show
```php
$section->getEpisode(3412)
$section->getEpisode('The One with the Candy Hearts');
```
