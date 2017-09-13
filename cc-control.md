# control ui

cc-control is a flexible control interface that generates ui elements based on your code. cc-control uses javas reflection features to step through your application and generate a ui 
for marked fields. 

To create a control for your code elements you use the CCProperty annotation. Annotations are a java feature that you can use to add metainformation to code elements like variables, methods 
and classes. cc-control scans through your application and searches for code elements that are marked with a CCProperty annotation and than creates handles to those elements to be able 
to change them. The handle implements features to read and write an element and to store its content. On top of the handle is the control this is a userinterface implementation to interact 
with your application with an ui. 

So how does it work? Lets start with a simple example. We have an application that contains some values we want to change. 

```java 
public class QuadRendering extends PApplet {

    private float x = 300;
    private float y = 300;
    private float width = 300;
    private float height = 300;

    public void setup() {

        noStroke();
        fill(0, 100);
    }

    public void draw() {
        background(255);
        rect(x, y, width, height);
    }

    public void settings() {
        size(800, 600);
    }

    static public void main(String[] passedArgs) {
        String[] appletArgs = new String[] { QuadRendering.class.getName() };
        if (passedArgs != null) {
            PApplet.main(concat(appletArgs, passedArgs));
        } else {
            PApplet.main(appletArgs);
        }
    }
}
```
So as you see in this application we simply drawing a rectangle, we want to change its position and dimension by controlling the x, y, width and height parameters. We do this by adding the CCProperty annotation.

```java
	@CCProperty(name = "x")
	private float _cX = 300;
	@CCProperty(name = "y")
	private float _cY = 300;
	@CCProperty(name = "width")
	private float _cWidth = 300;
	@CCProperty(name = "height")
	private float _cHeight = 300;
```

The annotation has some optional parameters that you can add, so far you can see the name parameter we will come to other ones soon. To now add the control interface, we have to add the object that actually scans through the application and generates the ui elements. So in setup we add the following.

```java
	public void setup() {
		_myController = new CCP5Controller(this);
	}
```
Now when you start the app you will see the control interface.

[[/images01/image01.png]]

So for now you can't see much. Notice the different elements of the control interface. 

[[/images01/image02.png]]

So far we will only look at the control browser. 

[[/images01/image03.png]]

The variables you want to control are inside an object your application. So to get to the controls you have to open the object tab by clicking on it.

[[/images01/image04.png]]

Now you see number boxes for all the variables you have annotated. You can control them by mouse and keyboard. To do so click in the numberbox you want to control. For control by mouse you simply click and drag draging upwards will increase the value dragging downwards will decrease it. 

[[/images01/image05.png | height="50%" width="50%"]]

![test image size](/images01/image05.png){:height="50%" width="50%"}

The amount is dependent on the cursor position. You will always change the digits before the cursor. Control by keyboard works the same click into the numberbox to increase press the up arrow button to decrease the down arrow button. Again the amount is based on the cursor position. You can also simply enter values. Note you can also enter mathematical expressions.