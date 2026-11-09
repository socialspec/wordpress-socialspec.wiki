
Filters the /.well-known/about.md document.

## Auto-generated Example

```php
/**
 * Filters the /.well-known/about.md document.
 *
 * @param string           $markdown 
 * @param WP_Post|\WP_User $source 
 * @param string           $html 
 * @return string The filtered value.
 */
function my_socialspec_about_md_callback( string $markdown = null, WP_Post|\WP_User $source, string $html ) {
    // Your code here.
    return null;
}
add_filter( 'socialspec_about_md', 'my_socialspec_about_md_callback', 10, 3 );
```

## Parameters

- *`string|null`* `$markdown` The Markdown document, null to send a 404.
- *`WP_Post|\WP_User`* `$source` The About page, or the user whose biographical info is used.
- *`string`* `$html` The rendered content.

## Files

- [includes/documents/class-about.php:86](https://github.com/socialspec/wordpress-socialspec/blob/main/includes/documents/class-about.php#L86)
```php
\apply_filters( 'socialspec_about_md', $markdown . "\n", $source, $html )
```



[← All Hooks](Hooks)
