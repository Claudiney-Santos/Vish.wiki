# Contributing
## Coding
Contributions are welcome! If you would like to contribute to Vish, please follow these steps:
1. Fork the repository
2. Create a new branch (`git checkout -b feature-branch`)
3. Make your changes and commit them (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature-branch`)
5. Create a new Pull Request
6. Optional: Consider adding a screenshot of your work in the PR description.

Note: Please ensure your code adheres to the existing coding style and includes appropriate tests.- This project is in active development. Features may change, and bugs may be present.


## Translating
An other way to contribute Vish is to help translating it in other languages. If you want to contribute to the translation of Vish, please follow these steps:
1. Fork the repository
2. Create a new branch (`git checkout -b translation-branch`)
3. Create a new translation file in `assets/models/lang/{language}.json` to add translations for the new language you want to add. **You can use the existing translations as a reference.**
4. Add the translations for the new language in the newly created file (Use a basic translator if you don't know the language, but please try to be as accurate as possible) and make sure that the key `language_name` is within the first 2 lines of the file.
5. Commit your changes (`git commit -am 'Add translation for [Language]'`)
6. Push to the branch (`git push origin translation-branch`)
7. Create a new Pull Request
8. To ensure your translation is correct, you can check it using [this script](https://github.com/Lluciocc/vish-utils/blob/main/check_trad.py)
 or by typing `bot, check [your_file.json]` in the PR comments.

**Note:** If your file contains additional keys, they will be flagged as extra keys. These should only be present if you have added something to the UI. If any keys are missing, please correct them before requesting a review.
