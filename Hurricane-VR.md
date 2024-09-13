## Hurricane VR (HVR) Hints

### Layers
HVR requires four layers being set up:
* Layer 8 - Player
* Layer 9 - DynamicPose
* Layer 20 - Grabbable
* Layer 21 - Hand

**Layer: VobRotatable**  
Vobs like chest (lids) and doors are rotatable and will leverage components HVRGrabbable and HVRPhysicsDoor to be interactable with our VR hand and become rotatable. Unfortunately these objects' world positions aren't fit for physics based interactions (rotations). We therefore add another _Layer 6 - VobRotatable_ which will not collide with the World mesh and other Vob objects. We also needed to set [RaycastLayermask](https://cloudwalker2020.github.io/HurricaneVR-Docs/api/HurricaneVR.Framework.Core.Grabbers.HVRHandGrabber.html#HurricaneVR_Framework_Core_Grabbers_HVRHandGrabber_RaycastLayermask) for both hands to interact also with the new layer (default: layer:Default + layer:Grabbable only).


## Workflow for Lock Picking

![PlantUML lock picking workflow in VR](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/Gothic-UnZENity-Project/Gothic-UnZENity/_plantuml/vr-lock-picking-sequence.txt)

