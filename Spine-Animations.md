## Create GameObject with animations

```java

JGameObject logo3 = Prefabs.createGameObject();
Prefabs.addComponent(logo3, new SpineRenderer("resources/animations/skeleton.json#arrow"));
Prefabs.addComponent(logo3, new Rigidbody());
Prefabs.addComponent(logo3, new RectangleCollider());
Prefabs.addComponent(logo3, new SpineTestComponent());
Prefabs.addComponent(logo3, new Camera());

```
**Camera** components sets view on this object. Camera will be folow this GameObject.

**Rigidbody** and **RectangleCollider** see [[Physic Scene|Use Physic on Scene]]

## Create test component which set start animation

```java

public class SpineTestComponent extends DefaultComponent {
	
	@Override
	public void start() {
		getGameObject().getComponent(SpineRenderer.class).setAnimation("run", true);
	}
}

```