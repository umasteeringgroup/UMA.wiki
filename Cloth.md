Setting up cloth

First create a [slot](https://github.com/umasteeringgroup/UMA/wiki/Slots) data asset that has cloth weights on it.

1. Create your source FBX like normal (as if you were just creating a regular slot from it), and then add it to a scene.

 
1) First, from your source **FBX** file, create a scene object from it.

2) Add a cloth component to your mesh.

3) Set the vertices weights for the cloth.

4) Create the [slot](https://umawiki.secretanorak.com/Slot) with the [slot](https://umawiki.secretanorak.com/Slot) builder. Currently, the "Slot Mesh" field will not accept your scene placed mesh, but you can drag and drop it on the "Drag Meshes here" area. You will need to set it's material to a cloth enabled material. See section "Creating an UMA Material with cloth".