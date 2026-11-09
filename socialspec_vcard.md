
Filters the /.well-known/contact.vcf document.

## Auto-generated Example

```php
/**
 * Filters the /.well-known/contact.vcf document.
 *
 * @param string             $vcard 
 * @param Socialspec\array[] $properties 
 * @return string The filtered value.
 */
function my_socialspec_vcard_callback( string $vcard = null, Socialspec\array[] $properties ) {
    // Your code here.
    return null;
}
add_filter( 'socialspec_vcard', 'my_socialspec_vcard_callback', 10, 2 );
```

## Parameters

- *`string|null`* `$vcard` The vCard, null to send a 404.
- *`Socialspec\array[]`* `$properties` The properties.

## Files

- [includes/documents/class-contact.php:90](https://github.com/socialspec/wordpress-socialspec/blob/main/includes/documents/class-contact.php#L90)
```php
\apply_filters( 'socialspec_vcard', \implode( "\r\n", $lines ) . "\r\n", $properties )
```



[← All Hooks](Hooks)
