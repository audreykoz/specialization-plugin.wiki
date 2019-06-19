# Replacing Icons in Views and Model Tree
Create a property called **_icon_** for an element and set this property's value to the path of your image file using the location specified in your settings configuration. 
For instance, if you've got a file plugins/com.archimatetool.editor_4.0.3.201707201522/img/logistic/factory.png, simply write logistic/factory.png

![proof of concept](https://user-images.githubusercontent.com/9281982/29636398-b9bebcd6-8850-11e7-8abf-83915abdfde8.png) 

The following file types are supported:
* JPG
* PNG 
* GIF
* BMP

You can change an icon's size using a property called **_icon size_** with "width x height" format or "auto" value to fit to the element's rectangle.
You may change the icon location using a property called **_icon location_** with "x , y" format or "center" value to center the image in the element's rectangle

Note: Transparent colors are supported when one is specified in the image file.
