This one is pretty much straightforward.
This is a class that tests the engine.

Inside we can find three methods:
```java
DisplayManager.createDisplay();
DisplayManager.updateDisplay();
DisplayManager.closeDisplay();
```
which are documented at the [DisplayManager](https://github.com/ivanorsolic/OriEngine/wiki/DisplayManager) page.

The only thing that could need explaining is the while loop:
```java
while(!Display.isCloseRequested()){
    DisplayManager.updateDisplay();
}
```
This is the main game loop. This is where all of the objects will be displayed, where the rendering will be taking place, etc.
The Display.isCloseRequested checks whether the user has pressed X in the top right corner of the Display, and if so, it is set to true. So in our while loop, we loop until the Display.isCloseRequested is set to true, and then we close the display.

##For quick reference, here is the full code with some comments:
```java
package engineTester;

import org.lwjgl.opengl.Display;

import renderEngine.DisplayManager;

//Testing Class
public class MainGameLoop {

	public static void main(String[] args) {
		
		//Opening the display using a method from DisplayManager
		DisplayManager.createDisplay();
		
		//game loop - this is where all the objects are displayed
		//where all the rendering is happening, etc.
		//!Display.isCloseRequested <-- run until the user presses X
		while(!Display.isCloseRequested()){
			
			//game logic
			//render
			
			//update the display every frame
			DisplayManager.updateDisplay();
			
		}
		
		//closing the display
		DisplayManager.closeDisplay();
	}

}
```