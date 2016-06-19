Is the fundament object Javity applications. In general case this is bag for components witch own position on the game world. 

## Parameters:
- _**name**_: human friendly object name.
- _**tag**_: identify object membership to group. It allow to fast access and recognize object type in event handler.
- _**objectId**_: unique object ID. Two GameObject with the same unique ID are equals.
- _**started**_: if **true** all components are after invoke awake and start methods. 
- _**dontDestroy**_: object will not be destroy between scene change. It survive to next scene, and be still avaiable.
- _**enabled**_: if **false** on the object components not is invoke update methods and object isn`t render.
- _**destroy**_: if **true** object is not avaiable on the scene

## Methods:

TODO