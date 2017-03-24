This plugin allow create your [Scene2d UI](https://github.com/libgdx/libgdx/wiki/Scene2d.ui) in XML file.
Before you start use this plugin is highly recommended familar with this two topic:

* [Scene2d UI](https://github.com/libgdx/libgdx/wiki/Scene2d.ui)
* [tablelayout](https://github.com/EsotericSoftware/tablelayout)

Example of view file:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<table name="root" debug="true" fillParent="true" expand-all="true"	fill-all="true">

	<button name="loginButton" text="Login" fill-all="true"/>
	<row/>
	<button name="registerButton" text="Register" fill-all="true"/>
	<row/>
	<button name="changeButton" text="Change password" fill-all="true"/>
	<row/>
	<button name="restoreButton" text="Forgot password" fill-all="true"/>

</table>

```

The xml`s files you can store in assets or load dynamic from file.