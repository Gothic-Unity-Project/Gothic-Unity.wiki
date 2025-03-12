<p align="center">
<img src="https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/e0dfc27e-02b0-4558-a927-d8163a51205a" alt="Gothic UnZENity Logo left of text 'Developer's Guide'">
</p>

This documentation is for developers of Gothic-UnZENity only. If you need support on playing the game, please visit [[Player's Guide]].

# 1. Setup

## Troubleshooting

**Q: When I start UnityEditor for the first time, I receive the following error: `The type or namespace name 'HurricaneVR' could not be found (are you missing a using directive or an assembly reference?)`**  
A: By default, our project is configured to work with Hurricane VR. To use this paid asset, you need to import your own installation inside /Assets/HurricaneVR. Alternatively, deactivate VR module and switch to Flat module to test the game in certain areas. For this, you need to do the following changes:
1. You need to deactive UnZENity-VR module compilation via:  
![image](https://github.com/user-attachments/assets/d217f12b-ff7c-4238-92d8-44aab1392b99)  
(It will alter _/ProjectSettings/ProjectSettings.asset_ and remove _GUZ_HVR_INSTALLED_ from key _Standalone_)
2. Open up the Bootstrap scene and double click on _GameManager.DeveloperConfig_.  
![image](https://github.com/user-attachments/assets/fe3debc5-654e-490a-89d5-d99727af55fe)

3. The configured _DeveloperConfig.asset_ will open, where you can change _Controls.GameControls_ from _HVR_ to _Flat_  
![image](https://github.com/user-attachments/assets/e4b64d4a-4da6-4c13-b6f9-8cc01fcc97ea)

4. Hit start end enjoy Gothic-UnZENity

---

**Q: My Hurricane VR hands are purple**  
A: The materials need to be converted to Universal Render Pipeline (URP) ones. UnZENity provides a menu for it: UnZENity->VR-> HVR - Convert Materials to URP
![image](https://github.com/user-attachments/assets/1bc982e9-a1e2-41db-818c-430dfd0d0a88)

