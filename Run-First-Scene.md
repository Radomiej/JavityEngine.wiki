### 1. Before start you must setup "run scene" in all platforms:

Desktop:

```java

import org.javity.engine.ext.JavityApplication;

import com.badlogic.gdx.backends.lwjgl.LwjglApplication;
import com.badlogic.gdx.backends.lwjgl.LwjglApplicationConfiguration;
import com.badlogic.gdx.backends.lwjgl.LwjglGraphics;

import pl.radomiej.test.Scene0Bulider;

public class DesktopLauncher {
	public static void main (String[] arg) {
		LwjglApplicationConfiguration config = new LwjglApplicationConfiguration();
		new LwjglApplication(new JavityApplication(new Scene0Bulider()), config);
	}
}

```

Android:

```java

public class AndroidLauncher extends AndroidApplication {
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		AndroidApplicationConfiguration config = new AndroidApplicationConfiguration();
		initialize(new JavityApplication(new SceneReciveMessageBulider()), config);
	}	
}

```




### 2. Create SceneBulider in **core** project which allow you instantiate gameobject on the scene before it run:

```java

public class SceneLoginBulider implements SceneBulider {
	@Override
	public void buildScene(Scene scene) {

		JGameObject canvas = scene.instantiateGameObject(new Vector2(0, 0));
		JXmlUi jCanvas = new JXmlUi("resources/views/login.xml", "internal/ui/uiskin.json");
		canvas.addComponent(jCanvas);
		canvas.addComponent(new LoginComponent());
		canvas.addComponent(new BackComponent());

	}
}


```

This above code is empty scene builder, you must create scene object:

```java
public class Scene0Bulider implements SceneBulider {
	@Override
	public Scene getScene() {
		Scene scene = new CustomScene();
                return scene;
	}
}
```

### This is example of object creating:
```java
JGameObject logo = scene.instantiateGameObject(new Vector2(100, 200));
logo.addComponent(new SpriteRenderer("resources/atlas/images.atlas#babel"));
logo.addComponent(new Rigidbody());
logo.addComponent(new RectangleCollider());
logo.addComponent(new ChangeScene());
``` 

Go to [[Basic Concepts|Basic Concepts]] for more details.