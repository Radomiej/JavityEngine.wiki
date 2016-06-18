In this example is show GUI scene:

```java

import org.javity.engine.CustomScene;
import org.javity.engine.JGameObject;
import org.javity.engine.JSceneManager;
import org.javity.engine.Prefabs;
import org.javity.engine.Scene;
import org.javity.engine.SceneBulider;
import org.javity.engine.gui.JCanvas;
import org.javity.engine.gui.JLabel;
import org.javity.engine.gui.JTextButton;
import org.javity.engine.gui.JTextField;
import org.javity.engine.gui.remote.RemoteInvoker;

import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.math.Vector2;

public class SceneGUIBulider implements SceneBulider{
	@Override
	public String getSceneJson() {
		JGameObject canvas = Prefabs.createGameObject();
		JCanvas jCanvas = new JCanvas();
		jCanvas.setSkinPath("internal/ui/uiskin.json");
		Prefabs.addComponent(canvas, jCanvas);
		
		JGameObject label = Prefabs.createGameObject();
		JLabel jLabel = new JLabel();
		jLabel.setText("Test");
		Prefabs.addComponent(label, jLabel);
		
		
		JGameObject button = Prefabs.createGameObject();
		button.getTransform().setParent(canvas);
		JTextButton jButton = new JTextButton();
		jButton.setText("Test Button");
		jButton.clickTarget = label;
		jButton.clickInvoke = new RemoteInvoker(JLabel.class, "setText" ,"Work OK!");
//		jButton.up = JResources.getSprite("badlogic.jpg");
//		jButton.down = JResources.getSprite("resources/atlas/images.atlas#babel");
//		jButton.checked = JResources.getSprite("resources/atlas/images.atlas#przycisk-no-ads");
		Prefabs.addComponent(button, jButton);
		
		JGameObject textField = Prefabs.createGameObject();
		textField.getTransform().setParent(canvas);
		JTextField jTextField = new JTextField();
		jTextField.fontColor = Color.BLUE;
		Prefabs.addComponent(textField, jTextField);
		
		Scene scene = new CustomScene();
		scene.instantiateGameObject(canvas, new Vector2(0, 0));
		scene.instantiateGameObject(label, new Vector2(50, 400));
		scene.instantiateGameObject(button, new Vector2(50, 100));
		
		scene.instantiateGameObject(textField, new Vector2(150, 100));
		
		String sceneJson = JSceneManager.saveToJson(scene);
//		System.out.println(sceneJson);
		return sceneJson;
	}
}


```

show:

![scene preview](https://photos-4.dropbox.com/t/2/AABxUvYaeFg-gVF2jABO_X-DjIKeofq-RuMHtWHPadZBIg/12/292777228/png/32x32/3/1466294400/0/2/2016-06-18%2021_18_54-JavityApplication.png/EJi14v8DGD4gBygH/_X2KEkWISRg6aeFHEeXGLdGrYKEgJ8hGTWr1JDVx0hU?size_mode=3&size=1600x1200)


In first you must create GameObject with Canvas component:


```java

 JGameObject canvas = Prefabs.createGameObject();
 JCanvas jCanvas = new JCanvas();
 jCanvas.setSkinPath("internal/ui/uiskin.json");
 Prefabs.addComponent(canvas, jCanvas);

```

 On them you can put diffrent GUI object like buttons, labels etc.

**Label:**

```java

	JGameObject label = Prefabs.createGameObject();
	JLabel jLabel = new JLabel();
	jLabel.setText("Test");
	Prefabs.addComponent(label, jLabel);

```

**TextButton:**

```java

	JGameObject button = Prefabs.createGameObject();
	button.getTransform().setParent(canvas);
	JTextButton jButton = new JTextButton();
	jButton.setText("Test Button");
	jButton.clickTarget = label;
	jButton.clickInvoke = new RemoteInvoker(JLabel.class, "setText" ,"Work OK!");
//	jButton.up = JResources.getSprite("badlogic.jpg");
//	jButton.down = JResources.getSprite("resources/atlas/images.atlas#babel");
//	jButton.checked = JResources.getSprite("resources/atlas/images.atlas#przycisk-no-ads");
	Prefabs.addComponent(button, jButton);

```

**TextField:**

```java

  JGameObject textField = Prefabs.createGameObject();
  textField.getTransform().setParent(canvas);
  JTextField jTextField = new JTextField();
  jTextField.fontColor = Color.BLUE;
  Prefabs.addComponent(textField, jTextField);

```