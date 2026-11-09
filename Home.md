The SocialSpec plugin publishes who you are, how to reach you and what you follow, in simple files that feed readers and social apps can read. It follows [SocialSpec](https://socialspec.org/).

## What gets published

| Document | Format | Spec |
| --- | --- | --- |
| `/.well-known/about.md` | Markdown | [AboutSpec](https://aboutspec.org/) |
| `/.well-known/contact.vcf` | vCard | [ContactSpec](https://contactspec.org/) |
| `/.well-known/following.opml` | OPML | [FollowSpec](https://followspec.org/) |

All three files and the core feeds are sent with `Access-Control-Allow-Origin: *`.

## Hooks

The plugin has filters and actions for every document. The full list is on the [Hooks](Hooks) page, generated from the source code.

### Documents

- [`socialspec_documents`](socialspec_documents): add, remove or replace the documents served at `/.well-known/`.

### About

- [`socialspec_about_page`](socialspec_about_page): the page published as `about.md`.
- [`socialspec_about_md`](socialspec_about_md): the Markdown document.

### Contact

- [`socialspec_vcard_properties`](socialspec_vcard_properties): the vCard properties, for example to add an email address.
- [`socialspec_vcard`](socialspec_vcard): the vCard document.

### Following

- [`socialspec_following`](socialspec_following): the feeds you follow, as OPML outline attributes.
- [`socialspec_following_opml_head`](socialspec_following_opml_head) (action): print more elements into the `<head>` of the OPML.
- [`socialspec_following_opml_body`](socialspec_following_opml_body) (action): print more outlines into the `<body>` of the OPML.

## Links

- [Source code](https://github.com/socialspec/wordpress-socialspec)
- [Issues](https://github.com/socialspec/wordpress-socialspec/issues)
