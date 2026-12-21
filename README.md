# standup

This is the code for [standup.co.uk](https://standup.co.uk/).

## Theme configuration

The site pins Minimal Improvements v1.0.0 in `_config.yml`. The team profiles
use `documents-collection.html` with each post's author key, retaining the
existing list order and headings without a local author-posts helper.

Additional site styles live in `_sass/minimal-improvements/_custom.scss`.
The theme owns `assets/css/main.scss` and supplies skin variables to this hook;
keep team avatars and review styles here rather than copying the entry point.

The inactive structured-data includes are still tracked separately in
[theme issue #19](https://github.com/davorg/minimal-improvements/issues/19).
