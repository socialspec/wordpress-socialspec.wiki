
Filters the page published as /.well-known/about.md.

## Auto-generated Example

```php
/**
 * Filters the page published as /.well-known/about.md.
 *
 * @param WP_Post|int $page 
 * @return WP_Post|int The filtered value.
 */
function my_socialspec_about_page_callback( WP_Post|int $page = null ) {
    // Your code here.
    return null;
}
add_filter( 'socialspec_about_page', 'my_socialspec_about_page_callback' );
```

## Parameters

- *`WP_Post|int|null`* `$page` The page selected in the settings, the /about page, or null.

## Files

- [includes/documents/class-about.php:49](https://github.com/socialspec/wordpress-socialspec/blob/main/includes/documents/class-about.php#L49)
```php
\apply_filters( 'socialspec_about_page', $page )
```



[← All Hooks](Hooks)
