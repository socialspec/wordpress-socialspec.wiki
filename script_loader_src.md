
This filter is documented in wp-includes/class-wp-scripts.php

## Auto-generated Example

```php
/**
 * This filter is documented in wp-includes/class-wp-scripts.php.
 *
 * @param mixed $src 
 * @param mixed $handle 
 * @return mixed The filtered value.
 */
function my_script_loader_src_callback( $src, $handle ) {
    // Your code here.
    return $src;
}
add_filter( 'script_loader_src', 'my_script_loader_src_callback', 10, 2 );
```

## Parameters

- `$src`
- `$handle`

## Files

- [includes/documents/class-following.php:128](https://github.com/socialspec/wordpress-socialspec/blob/main/includes/documents/class-following.php#L128)
```php
\apply_filters( 'script_loader_src', $src, $handle )
```



[← All Hooks](Hooks)
