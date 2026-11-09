## Auto-generated Example

```php
/**
 * Callback function for the 'the_content' filter.
 *
 * @param mixed $post_content 
 * @return mixed The filtered value.
 */
function my_the_content_callback( $post_content ) {
    // Your code here.
    return $post_content;
}
add_filter( 'the_content', 'my_the_content_callback' );
```

## Parameters

- `$post_content`

## Files

- [includes/documents/class-about.php:130](https://github.com/socialspec/wordpress-socialspec/blob/main/includes/documents/class-about.php#L130)
```php
\apply_filters( 'the_content', $page->post_content )
```



[← All Hooks](Hooks)
