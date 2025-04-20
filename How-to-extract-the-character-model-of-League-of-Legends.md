## Extract character resources

Download and install [Obsidian](https://github.com/Crauzer/Obsidian/releases/download/6.0.0-beta.2/Obsidian_6.0.0-beta.2_x64-setup.exe)

> Wad archive editor for League of Legends

Enter the characters directory of League of Legends `\Game\DATA\FINAL\Champions`

1. Open or drag the character **wad** file (e.g: `Zoe.wad.client`) into the **Obsidian**
2. Click the tab
3. Extract all resources to a new folder `Zoe`

<img src="https://github.com/user-attachments/assets/2a751d3b-c2a5-43ca-af27-1b621052bffc" width="600" />

### Convert `.tex` to `.dds`

If some textures are not successfully extracted to `.dds` format (still in `.tex` format), you can use [tex2dds](https://github.com/Morilli/Ritoddstex/releases/download/v1.3.1/tex2dds.exe) to convert them manually.

Just write a simple batch script `tex2dds.bat` to convert all `.tex` images at once:

```bash
for /r %%i in (*.tex) do (tex2dds.exe "%%i")
```

### Convert `.dds` to `.png`

Put `tex2dds.exe` and `tex2dds.bat` in the directory `Zoe\assets\characters\zoe\`, and then run `tex2dds.bat`.

By the way, `.dds` images can be converted to `.png` format using [DDStronk](https://github.com/scorpdx/ddstronk/releases/download/v1.0/DDStronk_win-x86.zip), just drop the `.dds` image onto `DDStronk.exe`.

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
