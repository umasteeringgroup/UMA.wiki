
== Mesh Hide Asset ==

[[File:MeshHide02.jpg|thumb|Example Mesh Hide Asset Inspector]]

To create a new Mesh Hide Asset, right mouse click in your project folders, select Create -&gt; UMA -&gt; Misc -&gt; Mesh Hide Asset.

[[File:MeshHide01.jpg]]


Once a new Mesh Hide Asset is created it takes a slot as an input.  Selecting a slot will display the slot and it&#039;s current triangle mask in the model viewer and allow you to select the &quot;Begin Editing&quot; button to go to the editing scene.



== Adding to Wardrobe Recipe ==

Once a Mesh Hide Asset is created and ready, to use it, it will need to be added to a wardrobe recipe.  It is simply added to the &quot;Mesh Hide Assets&quot; list found in wardrobe recipes.  This effectively means, when this wardrobe recipe is active on the UMA and the slot in the Mesh Hide Asset is found, then apply the triangle masking set up in the Mesh Hide Asset.

[[File:MeshHide04.jpg]]

== Editing Scene ==

Once you are ready to create the masking selection for a Mesh Hide Asset, select the asset and click &quot;Begin Editing&quot;.  A pop-up warning will let the user know to save the current save and change to a new empty scene with just the slot from the Mesh Hide Asset.

The editing scene will present a mesh of the intended slot for the user to select (&quot;Colored red&quot;) triangles that indicate to be hidden at runtime.
There are several options to aid the user in making these selections.

[[File:MeshHide03.jpg|800px]]


&#039;&#039;&#039;Selection:&#039;&#039;&#039;

Clear: clear the entire selection.

Select All: select all triangles.

Invert: invert the current selection.

The user can also click and drag to select multiple triangles with a selection box, hold shift and left click to &quot;paint&quot; selecting and hold alt to orbit.

&#039;&#039;&#039;Selection Mode&#039;&#039;&#039;

Choose &quot;Select&quot; or &quot;UnSelect&quot; to change what mode of selection you are in.

&#039;&#039;&#039;Options&#039;&#039;&#039;

Show Wireframe: Toggle wireframe on or off.

Backface Cull: Toggle whether to select or unselect triangle facing away from the camera or not.

Focus Mesh: Focus the camera on the mesh.

Save &amp; Return: Save the current selection and return to the previous scene.

Cancel Edits: Don&#039;t save the changes to the selection and return to the previous scene.

&#039;&#039;&#039;Advanced Tools&#039;&#039;&#039;

In the inspector are a couple advanced tools.  

First is an optional occlusion slot.  Select another slot and the wireframe mesh will be shown over the current mesh.  You can scale it outwards along it&#039;s normal using the &quot;occluder offset&quot;.

Select &quot;Raycast Hidden Faces&quot; to have the system attempt to automatically figure out with triangles are occluded by the selected occlusion slot.

The second option is to set selected triangles from a grayscale image of the uv map.  For each triangle&#039;s center pixel, if the grayscale value is above 0.5 then the triangle is selected otherwise it is set as not selected.

[[File:MeshHide05.jpg|800px]]