The avatar is the gameobject in the scene that, in conjuntion with the [[libraries]] holds the data to create the final object at runtime.

Currently, the necessary script is the &quot;DynamicCharacterAvatar&quot;.  There is also a handy prefab within the UMA folders called &quot;UMADynamicCharacterAvatar&quot;.


== Saving an Avatar ==

[[File:LoadAndSave01.jpg|frame]]

The &quot;Load and Save&quot; Menu can be accessed by selecting the top toolbar dropdown &quot;UMA-&gt;Load and Save&quot;.  Make sure an UMA is selected in the scene hierarchy before selecting a save option. These functions are designed to be used while the scene is running. 


There are 4 different save options.

*The &quot;Save Selected Avatar(s)&quot; options will work for non-[[dcs]] [[avatar]]s and [[dcs]] [[avatar]]s.

*The &quot;Save DynamicCharacterAvatar(s)&quot; options will only work for [[dcs]] [[avatar]]s. This is optimized for [[dcs]] [[avatar]]s and results in a smaller file.


Each version also has a save to &#039;&#039;Text&#039;&#039; option and a save to &#039;&#039;Asset&#039;&#039; option.

*The Text option will generate a text file listing all the UMA&#039;s attributes.

*The Asset option will generate an Unity asset file with the UMA&#039;s attributes.  This has the added benefit of being able to see and modify it in the inspector.

== Loading an Avatar ==

The &quot;Load and Save&quot; Menu can be accessed by selecting the top toolbar dropdown &quot;UMA-&gt;Load and Save&quot;.  Make sure you are running the scene, and an UMA is selected in the scene hierarchy  before selecting a load option.

There are two load options to select from when loading an UMA.  Either will work for a [[dcs]] avatar or non-[[dcs]] avatar.  

Use the &#039;&#039;text&#039;&#039; option if the avatar was saved in text format or &#039;&#039;asset&#039;&#039; if the avatar was saved in assets format.