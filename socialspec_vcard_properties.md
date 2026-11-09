
Filters the vCard properties of /.well-known/contact.vcf.

Each property is a pair of the name, with optional group and
parameters, and its value. Text values are escaped, URI values
(URL, PHOTO, …) are not, and arrays are structured values:

$properties[] = array( 'ADR;TYPE=WORK', array( '', '', 'Street 1', 'City', '', '12345', 'Country' ) );

## Auto-generated Example

```php
/**
 * Filters the vCard properties of /.well-known/contact.vcf.
 * 
 * Each property is a pair of the name, with optional group and
 * parameters, and its value. Text values are escaped, URI values
 * (URL, PHOTO, …) are not, and arrays are structured values:
 * 
 * $properties[] = array( 'ADR;TYPE=WORK', array( '', '', 'Street 1', 'City', '', '12345', 'Country' ) );.
 *
 * @param Socialspec\array[] $properties 
 * @param WP_User            $user 
 * @return Socialspec\array[] The filtered value.
 */
function my_socialspec_vcard_properties_callback( Socialspec\array[] $properties, WP_User $user = null ) {
    // Your code here.
    return $properties;
}
add_filter( 'socialspec_vcard_properties', 'my_socialspec_vcard_properties_callback', 10, 2 );
```

## Parameters

- *`Socialspec\array[]`* `$properties` The properties.
- *`WP_User|null`* `$user` The user who represents the site, or null for the site.

## Files

- [includes/documents/class-contact.php:70](https://github.com/socialspec/wordpress-socialspec/blob/main/includes/documents/class-contact.php#L70)
```php
\apply_filters( 'socialspec_vcard_properties', $properties, $user )
```



[← All Hooks](Hooks)
