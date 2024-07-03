# Maya

## Using the model checker

To use the model checker, launch it from the **LnD_Assets** shelf. It will open preconfigured with the things that we care about checking for. Feel free to use it to check other things—closing and then reopening the model checker will reset to the checkboxes to the options that are needed for export. 

Select the geo you want to check, then press **Run Checks on Selected / All**. Use the **Select Error Nodes** buttons to highlight the problem areas.

## Setting up Shading Groups/Texture Sets/Material Paths
Before you export your asset, you need to make sure that your Shading Groups are set properly in Maya. These drive the `usdmaterialpath`, which in turn sets the names of your Texture Sets in Substance Painter and the names of your shaders in Houdini.

To create a new Shading Group, select all of the geo you want in your shading group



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

1. Enable/Disable exporting this texture set
2. Texture set name
3. Enable/Disable exporting custom Masks
4. Override the texture set's normal resolution
5. Set the Normal Map source. You can use the combined Normal and Height map data, or just use the Normal data for more fine-grained control.
6. Set the Normal Map type. If your material is shiny with breakup, you should use the Bump Roughness map type. See the below image for how Bump Roughness maps fix distant shiny objects:
   <br><img src="https://rmanwiki.pixar.com/download/attachments/61609452/Bump-Roughness-Teapots.gif?version=1&modificationDate=1621647959202&api=v2" width="600"/>
7. Set the Displacement Map source. This is disabled by default, but you can use displacement data from either the Height channel or the Displacement channel
8. Info button. Hover over these for explanations of the dropdowns
9. Enable Material Variants. If you are exporting variants on the material, you can enable that here. If you leave it unchecked, the default material variant will be exported.
10. Type the material variant name here. It must be lower case and have no spaces or dashes
11. Press this button to export textures