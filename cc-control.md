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
Now when you start the app you will for the first time see the control interface.

![](https://github.com/texone/creativecomputing.wiki/blob/master/images01/image01.png)

So for now you can't see much. Notice the different elements of the control interface. 