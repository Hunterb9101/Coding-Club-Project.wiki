1. Make your way to the `windows` package, and create the class of your window. 

2. Have it extend the `Window` class. This provides the structure for the window to function properly. Your class should look like this:

``package windows;``
``public class MyWindow extends Window{``
``}``


3. If you are running Eclipse, you will get a ton of errors. This is because the `Window` class is abstract, and needs some functions defined for `MyWindow` to be a genuine Window. It needs the following:
    * A constructor
    * A draw function
    * A mouse press function
    * A key press function

The class should now look like this:



package windows;

import java.awt.Component;
import java.awt.event.KeyEvent;
import java.awt.event.MouseEvent;
import java.awt.image.BufferedImage;

public class MyWindow extends Window{
	public MyWindow(String name, boolean isStartup) {
		super(name, false); //There is already a startup window
        }

	@Override
	public BufferedImage draw(Component mainWindow) {
		return null;
	}

	@Override
	public void mousePressed(MouseEvent evt) {
	}

	@Override
	public void keyPressed(KeyEvent evt) {
	}
}
`
