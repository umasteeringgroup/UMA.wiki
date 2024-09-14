Setting up cloth

First create a [slot](https://github.com/umasteeringgroup/UMA/wiki/Slots) data asset that has cloth weights on it.

1. Create your source FBX like normal (as if you were just creating a regular slot from it), and then add it to a scene.

2. Add a cloth component to the created object.

3. Set the vertex weights for the cloth, following Unity guidelines.

4. Create the cloth slot with the Slot Builder. Setup the [Slot Builder] like normal. Drag the SkinnedMesh from the scene hierarchy to the box that says "Drag FBX GameObject or meshes here to generate all slots and overlays for the GameObject". 
Currently, the "Slot Mesh" field will not accept your scene placed mesh, but you can drag and drop it on the "Drag Meshes here" area. This will generate the slot in the location specified.

5. Create a new "UMAClothProperties" object. Adjust the cloth properties on the object as needed. (See the sample "UMAClothPropertiesExample" object):
<img width="463" alt="UMAClothProperties" src="https://github.com/user-attachments/assets/b7af5bdb-3814-4504-b39e-7d208e77b5b3">

6. Create a new UMARendererAsset. Assign the "UMAClothProperties" you created to the "Cloth Properties" field on the asset, and set any specific renderer properties. Cloth objects have their own renderer, so be sure to set it up like you need to make it work like your default renderer:
<img width="454" alt="umaClothRenderer" src="https://github.com/user-attachments/assets/eda644c1-2f60-429d-952d-b289b7f6f158">

7. Assign the renderer to your cloth slot:
<img width="460" alt="SlotWithClothRenderer" src="https://github.com/user-attachments/assets/7b66bba6-0390-4531-af62-9580b858e5ab">

You will probably need to add colliders to your character so the cloth correctly collides (Maybe not in some cases?) if so, add the "Physics Standard Recipe" or "Physics HD Recipe" recipes to the "Additional utility recipes" area of your DynamicCharacterAvatar:

<img width="457" alt="addPhysics" src="https://github.com/user-attachments/assets/2e0744d1-6601-4ec9-bfc1-43e00ee72214">

Don't forget to setup the physics layers - there's a helper object for that also called "CollisionMatrixFixer", but you will need to make sure this works with your project, and adjust the layers as needed.

The default physics layers for UMA are as follows:

		static int _defaultRagdollLayer = 8;
		static int _noCollisionLayer = 10;






