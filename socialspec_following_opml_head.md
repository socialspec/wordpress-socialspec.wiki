
Fires at the end of the head of /.well-known/following.opml.

Print OPML head elements, e.g. `<dateModified>` or `<ownerName>`, escaped for XML.

## Auto-generated Example

```php
/**
 * Fires at the end of the head of /.well-known/following.opml.
 * 
 * Print OPML head elements, e.g. `<dateModified>` or `<ownerName>`, escaped for XML.
 */
function my_socialspec_following_opml_head_callback() {
    // Your code here.
}
add_action( 'socialspec_following_opml_head', 'my_socialspec_following_opml_head_callback' );
```

## Files

- [templates/following-opml.php:37](https://github.com/socialspec/wordpress-socialspec/blob/main/templates/following-opml.php#L37)
```php
\do_action( 'socialspec_following_opml_head' )
```



[← All Hooks](Hooks)
