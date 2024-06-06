# Substance Painter Project Creation

## New project dialog

- **Template:** PBR - Metallic Roughness Alpha-blend
- **File:** Select asset USD file, subdivide if needed
- **Document Resolution:** as needed, only hero assets should be 4K, and even then only if needed
- **Normal Map Format:** OpenGL
- Check **Use UV Tile workflow**, even if you don't have any UDIMs
- **Color management:** OpenColorIO

## Initial project setup

For each texture set, in the *Texture Set Settings*:
- Adjust the Texture Set size if needed. Remember, different Texture Sets can be different sizes. Smaller is faster, so don't make it bigger than needed.
- Remove any channels you're not using (such as **Opacity** and **Emissive**). Unneeded channels will slow down both the Substance viewport and the final shader in render.
- Add any additional channels you need, such as **Specular level** or **Displacement**.
  - **Specular level** will drive the IOR of the material. You only need this map if the IOR varies across the texture set. Otherwise you can just set it in Houdini.
  - **Displacement** is an alternative to the Height map if you want your mesh displacement to be entirely independent of your normals.

Texture set settings: Remove unused channels
Add displacement/specular (IOR) channel/user channels as needed
Update viewport displacement settings as needed
Make sure you're set to the Technical display view