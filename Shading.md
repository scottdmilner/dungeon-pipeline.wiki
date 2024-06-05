# LnD Shading Documentation

## Substance Painter Project Creation

### New project dialog

- **Template:** PBR - Metallic Roughness Alpha-blend
- **File:** Select asset USD file, subdivide if needed
- **Document Resolution:** as needed, only hero assets should be 4K, and even then only if needed
- **Normal Map Format:** OpenGL
- Check **Use UV Tile workflow**, even if you don't have any UDIMs
- **Color management:** OpenColorIO

### Initial project setup

For each texture set, in the *Texture Set Settings*:
- Remove any unneeded channels

Texture set settings: Remove unused channels
Add displacement/specular (IOR) channel/user channels as needed
Update viewport displacement settings as needed
Make sure you're set to the Technical display view