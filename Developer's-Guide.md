<p align="center">
<img src="https://github.com/Gothic-UnZENity-Project/Gothic-UnZENity/assets/20187490/e0dfc27e-02b0-4558-a927-d8163a51205a" alt="Gothic UnZENity Logo left of text 'Developer's Guide'">
</p>

This documentation is for developers of Gothic-UnZENity only. If you need support on playing the game, please visit [[Player's Guide]].

# 1. Setup

## Troubleshooting

**Q: When I start UnityEditor for the first time, I receive the following error: `The type or namespace name 'HurricaneVR' could not be found (are you missing a using directive or an assembly reference?)`**  
A: By default, our project is configured to work with Hurricane VR. To use this paid asset, you need to import your own installation inside /Assets/HurricaneVR. Alternatively, switch to XR Interaction Toolkit (legacy) to test the game in certain areas. For this, you need to do the following changes:
1. You need to change _/ProjectSettings/ProjectSettings.asset_ and remove _GUZ_HVR_INSTALLED_ from key _Standalone_
2. Open up the Bootstrap scene and double click on _GameManager.Config_. The configured _GameConfiguration.asset_ will open, where you can change _Controls.GameControls_ from _HVR_ to _XRIT_
3. Hit start end enjoy Gothic-UnZENity
