While runtime you can add new GameObject or remove existing. 
To add new GameObject you must have Prefab or other exist GameObject to clone him. And you must set new position instantiate object.
Example:

```java

public class MapComponent extends DefaultComponent {
	private ArrayList<JGameObjectImpl> gameObject = new ArrayList<JGameObjectImpl>();
	
	int minZoom = 4;
	int maxZoom = 17;
	@Override
	public void start() {
		System.out.println("start Map");
		for(int x = minZoom; x < maxZoom; x++){
			JGameObject layer = Prefabs.createGameObject();
			Prefabs.addComponent(layer, new LayerComponent(x));
			
			layer = JSceneManager.current.instantiateGameObject(layer, getTransform().getPosition());
			layer.getTransform().setParent(getGameObject());			
		}		
	}	
}

``` 