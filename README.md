# sarahlean.com
This is my website repository, check it out to find out more about me.

## Dependencies

This static site has no package manifests or build dependencies. Font Awesome
is loaded from cdnjs and pinned to 6.7.2; when updating it in [index.html](index.html),
also replace its SHA-384 integrity hash and check the contact icons. Version 7
changes default icon sizing, so it requires a separate visual review.

Google Fonts and the analytics scripts use unversioned provider URLs.
Dependabot cannot update these HTML CDN references directly.