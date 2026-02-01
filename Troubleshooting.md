# 🛠 Troubleshooting

Having issues? Check the solutions below.

### My model isn't showing up in the list
* **Check the folder:** Ensure the file is exactly in the `/Download/` folder of the headset, not in a subfolder.
* **Check the extension:** The file must end in `.glb`. We do not support `.gltf` (with separate textures), `.fbx`, or `.zip` files yet.

### The app crashes when loading a model
* **Poly Count:** Extremely high-poly models (millions of polygons) might run out of memory on the Quest 3. Try simplifying the mesh in Blender (Decimate modifier) before exporting.
* **Texture Size:** 8K textures can cause memory crashes. We recommend using 2K or 4K textures for standalone VR.

### Mixed Reality (Passthrough) is black
* Ensure you have granted **Spatial Data** permissions.
* Go to: `Settings` -> `Apps` -> `Permissions` -> `Glimpse GLB` -> Enable Spatial Data.

### How do I contact support?
If your issue isn't listed here, please open a [Bug Report on GitHub](https://github.com/patrickgoud2/Glimpse-glb/issues) or email us at `info@patrickgoud.com`.