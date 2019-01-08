This Plug-in Project was created to work under an IDE called "ISCDE", developed in ISCTE-IUL.

This component allows people to view class information organized in the form of tables, whenever a class is clicked in the ProjectBrowser component a new tab will open and display the opened class information.


![imagem](https://user-images.githubusercontent.com/32704209/50741172-8d7bc480-11f1-11e9-92d6-85d261167323.png)

It also provides the option to filter the tables through Check Buttons each one corresponding to one Modifier. <br>
Additionally there's a "Reset All Filters" button which clears all apllied filters on the View.

When an item of a Table is doubleclicked, it'll open the respective file in the Editor and highlight the clicked object's position.

![imagem](https://user-images.githubusercontent.com/32704209/50741380-6246a480-11f4-11e9-97df-1a62542b7004.png)

This component also provides extension point utilities:

 -The extension has the possibility of sending one or more Strings of their choice to be added to the Filter.

 -The action resulting from a doubleclick on a table can be modified if the extension desires it.

 -The extension can modify the already existing filtering condition with other ones more appropriate for the extension's objective. The overwrite of the condition can be done by checking the button "Extension Filter". 




