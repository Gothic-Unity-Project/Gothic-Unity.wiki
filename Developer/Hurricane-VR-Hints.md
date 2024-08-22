## Hurricane VR (HVR) Hints

### Layers
HVR comes with four layers intended at the following slots:
* Layer 8 - Player
* Layer 9 - DynamicPose
* Layer 20 - Grabbable
* Layer 21 - Hand

Vobs like chest (lids) and doors are rotatable and will leverage components HVRGrabbable and HVRPhysicsDoor to be interactable with our VR hand and become rotatable. Unfortunately these objects' world positions aren't fit for physics based interactions (rotations). We therefore add another _Layer 6 - VobRotatable_ which will not collide with the World mesh and other Vob objects.