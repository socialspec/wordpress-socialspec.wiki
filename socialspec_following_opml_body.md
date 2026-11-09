
Fires at the end of the body of /.well-known/following.opml.

Print more outlines, e.g. nested ones, escaped for XML.

## Auto-generated Example

```php
/**
 * Fires at the end of the body of /.well-known/following.opml.
 * 
 * Print more outlines, e.g. nested ones, escaped for XML.
 *
 * @param Socialspec\array[] $outlines 
 */
function my_socialspec_following_opml_body_callback( Socialspec\array[] $outlines ) {
    // Your code here.
}
add_action( 'socialspec_following_opml_body', 'my_socialspec_following_opml_body_callback' );
```

## Parameters

- *`Socialspec\array[]`* `$outlines` The outlines printed before.

## Files

- [templates/following-opml.php:52](https://github.com/socialspec/wordpress-socialspec/blob/main/templates/following-opml.php#L52)
```php
\do_action( 'socialspec_following_opml_body', $args['outlines'] )
```



[← All Hooks](Hooks)
