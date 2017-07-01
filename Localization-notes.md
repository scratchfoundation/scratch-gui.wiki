This page will probably end up with instructions for localizing the gui. Right now it's just notes regarding the setup.

We're using Chromei18n json instead of just KeyValueJson because it includes a description field where we can add instructions for translators.

## structure
* `babel-plugin-react-intl` generates messages files in `build/messages/...`
* `build/translations/en.json` is the combined messages (generated)

Example configuration for transifex:
```
> tx set --auto-local -r experimental-scratch.scratch-gui 'build/translations/<lang>.json' -s en --type CHROME --source-file build/translations/en.json
```
This sets the `build/translations/en.json` file as the english source. Other translations pulled from transifex are expected to be in `build/translations/<lang>.json` This is probably temporary as we'll probably publish translations in scratchr2_translations (or a new repo)

Translations for use, probably one of:
* `build/static/messages.json - combined translations converted to the following structure:
```
{ 
    "en": {"messageId1": "some string", "messageId2": "another string", ...}, 
    "es": {"messageId1": "some string in spanish", "messageId2": "another string in spanish", ...},
    "fr": {"messageId1": "some string in french", "messageId2": "another string in french", ...}
    ...
}
```

* `build/static/locales/<lang>.json` - Converted message files, one for each language, where each entry is the message-id, with the translation value
## questions
1. Add scratch 3.0 translations to scratchr2_translations or start a new repo? If we start a new repo should the www ones move?
2. Create combined messages json with strings for all languages, or one file per language? (probably all languages)
3. Is the messages file .json, or .js e.g., `const messages = {...};`
