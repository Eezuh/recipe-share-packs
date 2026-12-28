# Recipe Share App language packs

Translation models. The app downloads them from this repository's releases.

| Files | Translates |
|---|---|
| `nlen.model.bin.gz`, `nlen.vocab.spm.gz` | Dutch to English |
| `ennl.model.bin.gz`, `ennl.vocab.spm.gz` | English to Dutch |

These models were made by Mozilla for Firefox. Their contents are unchanged. They are available under the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/). The source is at https://github.com/mozilla/translations.

Never change a file in an existing release: the app checks each file and refuses a changed one. Put a new version in a new release.
