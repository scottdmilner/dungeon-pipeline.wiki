# Substance Painter

## New project dialog

- **Template:** PBR - Metallic Roughness Alpha-blend
- **File:** Select asset USD file, subdivide if needed
- **Document Resolution:** as needed, only hero assets should be 4K, and even then only if needed
- **Normal Map Format:** OpenGL
- Check **Use UV Tile workflow**, even if you don't have any UDIMs
- **Color management:** OpenColorIO

## Initial project setup

For each texture set, in the *Texture Set Settings*:
- Adjust the Texture Set size if needed. Remember, different Texture Sets can be different sizes. Smaller is faster, don't make it bigger than needed.
- Remove any channels you're not using (such as **Opacity** and **Emissive**). Unneeded channels will slow down both the Substance viewport and the final shader in render.
- Add any additional channels you need, such as **Specular level** or **Displacement**.
  - **Specular level** will drive the IOR (reflectivity relative to the normal) of the material. You only need this map if the IOR varies across the texture set. Otherwise you can just set it in Houdini.
  - **Displacement** can be optionally used alongside the Height map. This gives you more control over which height detail is physical displacement (this map), and which height detail is in the normals (height and normal maps).

If you want physical displacement in viewport, in the Shader Settings, scroll down to *Displacement & Tesselation* and adjust the Scale, Subdivision Count, and Source Channel as needed.

Finally, make sure that your viewport Display View is set to **Rec.709 - Technical**.

## Export Settings

![texture_publisher_numbered](https://github.com/scottdmilner/dungeon-pipeline/assets/16693178/eae18d86-97c7-4e66-a1ab-e5487dbadb69)

