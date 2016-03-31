Panel can use as scenes where you put labels, buttons. As the codes you add the components may be put in your panel's constructor, and you will deal the click events in your panel, we recommend you to define your panel extends Panel and then new it.

Create a panel by following methods:
``` java
// panel with the frame it's on, it's x, y, width, height, and its style
YourPanel panel1 = new YourPanel(frame, x, y, width, height, style);

// if you don't set style, it will use Style.PANEL by default
YourPanel panel2 = new YourPanel(frame, x, y, width, height);

// specially, if you don't set its coordinate and size, it will fill the whole frame
// on this condition the panel is just a scene 
YourPanel panel3 = new YourPanel(frame);
```

Special note that the parameter x, y, width, height can be between 0 ~ 1. The parameter will then use as a proportion basing on the parent frame's size.

Panel deals its components' events like the click on its button in its onXXX() functions. A typical panel may be like this:
``` java
class YourPanel extends Panel {

    public YourPanel(Frame frame) {
        super(frame);
        Button btn = new Button(this, 0, 0, 100, 50, "button");
    }

    public void onClick(Component c) {
        if (c == btn) System.out.println("clicked");
    }
}
```

   
