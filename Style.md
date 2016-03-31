Style can be used when you want to create a unique component.

Use `Style.create()` can get an empty style. It's equal to use `Style.create(Style.EMPTY)`. By using this, you can create components just with Swing's style. It may be fit for traditional desktop applications.

Use `Style.create(Style.BUTTON)` to create style for button with images. Then you add images on this style. The codes may like this:
``` java
Style style = Style.create(Style.BUTTON);
style.setIcon(new ImageIcon("normal.png"));
style.setRolloverIcon(new ImageIcon("rollover.png"));
style.setPressedIcon(new ImageIcon("pressed.png"));
Button btn1 = new Button(this, 0, 0, 100, 50, style);
```

Use `Style.create(Style.PANEL)` to create style for a panel. The panel is transparent by default so it is useful to be a layer in games. We recommend using panel as an empty container and adding labels, buttons on it as background or other sprites.

Note that as style is not bound to a component and Swing has its own way to show components, after you initialize a component with the style, your change to this style won't affect the component. If you need to change the style after initializing, directly use `component.setXXX(xxx)` method.

List of attributes that you can edit:
`Common: opaque, background, foreground, font`
`Button: borderPainted, contentAreaFilled, icon, rolloverIcon, pressedIcon`

Will add more if need.