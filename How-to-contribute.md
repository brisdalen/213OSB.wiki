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

![The workflow model illustrated](https://i.gyazo.com/56b1908bad25363bf6e99d42eae44468.png)

### To add new games to the project
1. First of all, you need to create your game, in either Godot or Java, but we recommend Godot. Create the game in its own folder inside the cloned repository.
2. After your game is finished, create an Exports folder, and create separate folders for which operating systems you want your game to be for. In Godot it is very simple to export your game for Windows, macOS and linux systems, so if your game is made in Godot, create a `windows`, `mac` and `linux` folder, and export versions into the corresponding folder.
* 2.1 We have not added support for pure-java games yet, but assume you could add your game classes in its own package and call it as long as you have some sort of "startGame()" method that can easily be called upon.
3. After your game is successfully exported, you need to add a JButton in the `private void addGameLaunchers` method found in `GameMenu.java`.
4. After adding the initial button, you have to add a listener with the correct path under every operating system check. If you haven't exported it for one of the operating systems, you can use the following line:  
`<button name>.addActionListener(e -> notSupportedError("<the OS not supported>"));`, where you replace `<button name>` with the JButton variable name declared in step 3, and `<the OS not supported>` with the operating system you have not exported your game for. An example from the source code:  
`launchGame2.addActionListener(e -> notSupportedError("windows"));`
5. Finally, you have to add the new launcher to the list of launchers, currently found before the for-each loop in the `private void addGameLaunchers` method. as of commit ID [`afa4891`](https://github.com/brisdalen/213OSB/tree/afa4891f448994135f60b2a70ce17bc90197bb69), this can be seen at line 173 and 174 in `interface/src/GameMenu.java`.

We hope to see some exciting game ideas from you!