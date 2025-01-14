## Extract character resources

Download and install [Obsidian](https://github.com/Crauzer/Obsidian/releases/download/6.0.0-beta.2/Obsidian_6.0.0-beta.2_x64-setup.exe)

> Wad archive editor for League of Legends

Enter the characters directory of League of Legends `\Game\DATA\FINAL\Champions`

1. Open or drag the character **wad** file (e.g: `Zoe.wad.client`) into the **Obsidian**
2. Click the tab
3. Extract all resources to a new folder `Zoe`

<img src="https://github.com/user-attachments/assets/2a751d3b-c2a5-43ca-af27-1b621052bffc" width="600" />

## Generate `.glb` model file

Download and unzip [lol2gltf](https://github.com/Crauzer/lol2gltf/releases/download/3.0.2/lol2gltf_3.0.2.zip)

> Convert between League of Legends mesh formats and the glTF runtime format

1. Select skin file `Zoe\assets\characters\zoe\skins\base\zoe_base.skn`
2. Select skeleton file `Zoe\assets\characters\zoe\skins\base\zoe_base.skl`
3. Select material textures `Zoe\assets\characters\zoe\skins\base\zoe_base_*.dds`
4. Add animations `Zoe\assets\characters\zoe\skins\base\animations\*.anm`
5. Export to `Zoe.glb` (glTF Binary)

You can test the generated `.glb` model file on [https://www.gltfeditor.com/](https://www.gltfeditor.com/)

<img src="https://github.com/user-attachments/assets/71808b8b-9aec-455b-9cb6-47d2aec6fea4" width="600" />
