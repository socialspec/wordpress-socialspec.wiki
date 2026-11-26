
Filters the documents served at /.well-known/.

Remove an entry to disable an API, or add a `Socialspec\Document`.
Rewrite rules are generated from the keys, so flush them after a change.

## Auto-generated Example

```php
/**
 * Filters the documents served at /.well-known/.
 * 
 * Remove an entry to disable an API, or add a `Socialspec\Document`.
 * Rewrite rules are generated from the keys, so flush them after a change.
 *
 * @param array<string, $Document> 
 * @return array<string, The filtered value.
 */
function my_socialspec_documents_callback( array<string, Document> ) {
    // Your code here.
    return Document>;
}
add_filter( 'socialspec_documents', 'my_socialspec_documents_callback' );
```

## Parameters

- *`array<string,`* `Document>` $documents File name => document.

## Files

- [includes/class-socialspec.php:63](https://github.com/socialspec/wordpress-socialspec/blob/main/includes/class-socialspec.php#L63)
```php
\apply_filters(
			'socialspec_documents',
			array(
				'following.opml' => new Following(),
				'about.md'       => new About(),
				'contact.vcf'    => new Contact(),
			)
		)
```



[← All Hooks](Hooks)
