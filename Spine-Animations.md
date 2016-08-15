## Create GameObject with animations

```java

JGameObject arrowMan= scene.instantiateGameObject(new Vector2(50, 250));
arrowMan.addComponent(new SpineRenderer("resources/animations/skeleton.json#arrow"));

```

## Create test component which set start animation

```java

public class SpineTestComponent extends DefaultComponent {
	
	@Override
	public void start() {
		getGameObject().getComponent(SpineRenderer.class).setAnimation("run", true);
	}
}

```