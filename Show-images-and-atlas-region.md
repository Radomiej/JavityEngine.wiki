If you need show image from single image file or atlas file you can use SpriteRenderer component.

Show image:
```java

JGameObject logo = scene.instantiateGameObject(new Vector2(100, 200));
logo.addComponent(new SpriteRenderer("resources/atlas/images.png"));

```

Show image region:

```java

JGameObject logo = scene.instantiateGameObject(new Vector2(100, 200));
logo.addComponent(new SpriteRenderer("resources/atlas/images.atlas#regionName"));

```


*Supported image format are: .png, .jpg, .bmp