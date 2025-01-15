## Get the character model and voices

1. Extract the character model and voices of **League of Legends** and generate `.glb` model file
2. Extract the character voices of **League of Legends**
3. Put them in the models directory of the application

```
desktop-lol-champion
    └ models
        └ Yasuo
            ├ Yasuo.glb
            └ Voices
                ├ File0341.ogg
                └ ...
```

4. Right click on the tray icon and open the **Editor**

<img src="https://github.com/user-attachments/assets/7c060e17-d201-4078-895b-f48ae0c2b1f9" width="600" />

## Edit the app’s model data

1. 【Model】 Open `\desktop-lol-champion\models\Yasuo\Yasuo.glb`
2. 【Data】 Add a new animation group
3. 【Model】 Add animation to animation group
4. 【Data】 Select the added animation
5. 【Controls】 Configure animation properties (visible meshes, scale, position, rotation, etc.)
6. 【Voices】 Set the animation voice (_optional_)
7. 【Data】 After editing all animation groups, save the data

<img src="https://github.com/user-attachments/assets/7579c266-610e-43b1-b4bd-55df74ea67b6" width="600" />

## Use the edited model

1. Close the **Editor**
2. Right click on the tray icon and switch the **Model** to the one we edited
