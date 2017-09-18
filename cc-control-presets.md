- [control ui data and preset handling](#control-ui-data-and-preset-handling)
  * [handle subpresets](#handle-subpresets)
  * [copy data](#copy-data)

# control ui data and preset handling

with cc-control you can not only control your application but also save and load presets. You can create a preset on any level of your ui tree. To do so simply right click on the control object tab and choose *add preset*.

[[/images01-presets/image01.png]]

After clicking a message box appears where you can enter the name for the preset.

[[/images01-presets/image02.png]]

Click on *OK* to save the preset.

[[/images01-presets/image03.png]]

To load a preset also right click on the control object tab. In the context menue choose preset to than see a list of all presets. Select the preset you want to load by clicking on it.

[[/images01-presets/image04.png]]

Presets are stored in the settings folder inside your application. When you store a preset a folder for the class of the object instance is created. If you have multiple instances of a class in your ui they share the same presets. The name of the preset is taken from its file name. So you can change the file names of the presets once you restart your application it will start with new preset names.

To remove a preset you can either select the preset and than right click on the control object tab and and than click *remove current preset* ore remove the preset file from the browser when your application is closed.

To update a preset load the preset you want to update so that it is active. Make your changes and than select *update current preset* from the context menue. 

## handle subpresets

If you add a preset on a higher level of you control tree but already have a preset on a lower level object you have to decide how the preset is stored.

```java 
private class Quad {
  @CCProperty(name = "x", min = 0, max = 500)
    private float _cX = 300;
  @CCProperty(name = "y", min = 0, max = 500)
    private float _cY = 100;
  @CCProperty(name = "width", min = 0, max = 200)
    private float _cWidth = 100;
  @CCProperty(name = "height", min = 0, max = 200)
    private float _cHeight = 100;

  public void draw() {
    background(255);
    rect(_cX, _cY, _cWidth, _cHeight);
  }
}

private class QuadCont {
  @CCProperty(name = "quad")
    private Quad _cQuad = new Quad();
}
```

[[/images01-presets/image05.png]]

In the ui you see the control object tab for the quad object below the control object tab for the container object. So if you do now add a preset for the quad object it is a subpreset on the container objects level. To follow this add a preset for the quad object and than for the container object. The following dialog will apear. 

[[/images01-presets/image06.png]]

When you add a preset cc-control does automatically check if there exist presets on sublevel objects if this is the case it asks you how to handle preset creation.

[[/images01-presets/image07.png]]

So you have the following options.

* save self contained 
* save with updated presets
* save with restored presets

When you save you preset selfcontained it will simply ignore subpresets and store the data in one preset even if there exist subpresets.

Save with updated presets means when you add a preset it will only store the data for objects without a subpreset, for objects that have a preset selected it will store the reference preset name and update this preset.

When you save the preset with restored subpresets it behaves similar to the save with updated presets version but restore the settings of objects with active presets.

## copy data

Sometimes you just want to copy and paste values from one control to another. For cc-control this works on any control object level as long as the object instances are the same. So you can copy the data from one number control to another but also from on complex object instance to another as long as they are of the same type.

[[/images01-presets/image08.png]]

To copy and paste data again simply right click on the control and select copy or paste from the context menue.

You can also export and import data for controls. Right click on the control and select export or import. When you export the data a preset file is exported to a location of your choice. This file can than be imported in another application. You could also import presets from another application as long as the types and data is matching.

