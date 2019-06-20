# Replacing Icons in Views and the Model Tree
Create a property called "**_icon_**" for an element and set this property's value to the path of your image file using the location specified in your settings configuration. 
For example, if you've specified a folder location as "logistic" for the path "plugins/com.archimatetool.editor_4.0.3.201707201522/img/logistic", and an image file inside that folder called "factory.png" simply write "logistic/factory.png". 

![proof of concept](https://user-images.githubusercontent.com/9281982/29636398-b9bebcd6-8850-11e7-8abf-83915abdfde8.png) 

The following file types are supported:
* JPG
* PNG 
* GIF
* BMP

You can change an icon's size using a property called "**_icon size_**" with "width x height" format or "auto" value to fit to the element's rectangle.
You may change the icon location using a property called "**_icon location_**" with "x , y" format or "center" value to center the image in the element's rectangle

Note: Transparent colors are supported when they are specified in the image file.

Additionally, you can replace an icon for an element inside a view by selecting the view, then selecting the element. A selection menu should appear called "Replace Icon". 

![icon_menu](https://github.com/audreykoz/specialization-plugin/blob/master/sources/help/html/replaceiconmenu.png)
