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
3. Create a new translation file in `assets/model/{language}.json` to add translations for the new language you want to add. **You can use the existing translations as a reference.**
4. Add the translations for the new language in the newly created file (Use a basic translator if you don't know the language, but please try to be as accurate as possible) and make sure to include translations for the language name (e.g. "lang_en", "lang_fr", etc.) so that it can be displayed in the settings.
5. Add the new language to the language combo box in `ui/settings.py` (You should update `_build_language_section` to add the new language to the combo box and also update `refresh_ui_texts` function to update the language name in the combo box when the language is changed with `update_combo_item` function)
6. Commit your changes (`git commit -am 'Add translation for [Language]'`)
7. Push to the branch (`git push origin translation-branch`)
8. Create a new Pull Request

# Developer Guide

## General 
The Application is written using Python3 and the PySide6 (Qt) UI libary.
Before running the application make sure PySide6 is installed. (`pip install pyside6`)

## Branching
New features, bugfixes and translations should be developed on separate branches.
Note: The repo uses "Squash and Merge" on Pull Requests, so the number ob commits on a development branch does not affect the resulting Commit on `master`. Feel free to change/revise committed implementations as much as you like.

## Translation
All texts that are visible in the UI should be translated. If you add a new text element use the `Traduction.get_trad(key, value)` method to get the displayed text and add corresponding translation keys to the language specific json files in `assests/models/*.json` instead of hard coding the text string. 
Please Note: While you are not required to translate all texts you've added into all languages please create a translation issue after your PR has been merged.

## Creating a new Node
A standard note consits of a node_type, category, label and description. To create a new node the folling points have to be kept in mind:
1. The `node_type` and `label` must be the same in `@register_node()` and `super().__init__()`
2. A node class must ultimatily be derivied from `BaseNode` (e.g. math operation inherits from `MathNode` which inherits from `BaseNode`)
3. Each type of node should have a distinct color (exeception: same functionalliy but diffent Port Types (e.g. equals))
4. Each Port should have a tooltip

```python
@register_node("string_constant", category="Constants", label="String Constant", description="Represents a string constant value")
class StringConstantNode(BaseNode):
    def __init__(self):
        super().__init__("string_constant", "String Constant", "#BDC3C7")
        self.add_output("Value", PortType.STRING, "String value")
        self.properties["value"] = ""

    def emit_bash_value(self, context: BashContext) -> str:
        return f'"{self.properties.get("value", "")}"'
```

# References

* [PySide6 documentation](https://doc.qt.io/qtforpython-6/index.html)