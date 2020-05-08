Now the exciting question everybody is dying to know the answer to: How do I contribute to this wonderful open source project!? You have certainly found the correct wiki page for that!

## Requirements
In order to contribute you must install one or more of the following, depending on which parts of the project you want to contribute to:

* For the interface, you will need to download the Java Development Kit, and that's it. Feel free to use whatever IDE you want. 

* For games, you will need to download the Godot game engine. Of course, you can create games from the ground up using Java (and we would accept neat java games as well) aswell, but we will _not_ accept games made using Unity, Unreal Engine or otherwise. 

* For property file translations, suggestions for code documentation, typos and the sort any normal text editor will do fine. Property files can be found in the resources folder, under i.e. buttons, uitext, etc. If you want to add a new translation, follow the file name format of the folder. For example, to translate new buttons add the file `ButtonText_<Language initials>_<dialect>.properties`. 
For example, if you would like to start a swedish translation of the buttons in the interface, you would create a file in the buttons folder called `ButtonText_SE_svealand.properties`, and then add the language initials to the config.properties in the settings folder.

## Contribution process
To contribute to the project, you would have to follow our internal development process:
1. Fork the main repository
2. Clone your own fork
3. Work on whatever you want that you want to contribute with (anything and everythign is appreciated greatly!) and push this to your personal branch. Remember to add unnecessary files to .gitignore. Push only java-, property-, text- or game files.
4. Send a pull request to the main repository's 'dev' branch (`brisdalen/dev`) with either self-explanatory commit messages or comments otherwise.
5. We will review your pull requests, and try to get in contact with you if there are changes we have questions about (firstly as review-comments on the pull request itself). 
6. If the review is successful, we will accept the pull request and add you to the [list of contributors!](https://github.com/brisdalen/213OSB/wiki/List-of-contributors)