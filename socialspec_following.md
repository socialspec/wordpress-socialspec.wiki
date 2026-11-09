
Filters the feeds listed in /.well-known/following.opml.

Each feed is an array of OPML outline attributes and needs an `xmlUrl`:

array(
'type'    => 'rss',
'text'    => 'Kottke',
'htmlUrl' => 'https://kottke.org/',
'xmlUrl'  => 'https://feeds.kottke.org/main',
)

bookmarks with a feed, if the Link Manager is enabled.

## Auto-generated Example

```php
/**
 * Filters the feeds listed in /.well-known/following.opml.
 * 
 * Each feed is an array of OPML outline attributes and needs an `xmlUrl`:
 * 
 * array(
 * 'type'    => 'rss',
 * 'text'    => 'Kottke',
 * 'htmlUrl' => 'https://kottke.org/',
 * 'xmlUrl'  => 'https://feeds.kottke.org/main',
 * )
 * 
 * bookmarks with a feed, if the Link Manager is enabled.
 *
 * @param Socialspec\array[] $outlines 
 * @return Socialspec\array[] The filtered value.
 */
function my_socialspec_following_callback( Socialspec\array[] $outlines ) {
    // Your code here.
    return $outlines;
}
add_filter( 'socialspec_following', 'my_socialspec_following_callback' );
```

## Parameters

- *`Socialspec\array[]`* `$outlines` The outlines. Defaults to the Link Manager

## Files

- [includes/documents/class-following.php:65](https://github.com/socialspec/wordpress-socialspec/blob/main/includes/documents/class-following.php#L65)
```php
\apply_filters( 'socialspec_following', $this->get_bookmarks() )
```



[← All Hooks](Hooks)
