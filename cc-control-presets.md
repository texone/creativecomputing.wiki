# control ui preset handling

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