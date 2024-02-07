# Goal
Let's suppose that we have a Geckolib Model in blockbench and we would like to use it on our NPC.
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/0ee7bf59-7a39-45d6-8a35-d2a5d6150f0c)
# Creating a resource pack (1.16.5)
Let's create a resource pack.<br>
First we need to create a folder with pack.mcmeta file and assets folder.<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/7dfe0a6f-dd01-46c2-af53-fdc637aebffd)
<br>
In pack.mcmeta we should write something like that<br>
```
{
  "pack": {
    "pack_format": 6,
    "description": "CNPC-Gecko-Addon resource pack by Goodbird"
  }
}
```
<br>In assets we need to create a folder with our resource pack name, in my case it's geckomodels.
<br>And that folder will have three folders in it<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/7b382f11-cc9f-4ba0-8e7d-35c9dcb5fcdd)
<br>The first will contain animations, the second is for models and the third is for textures.
<br>In the texture one we should create a subfolder entity.
<br> The resource pack structure is done!
# Exporting blockbench model
First of all lets export the **model** itself (set of cubes and bones) into a .geo.json file.<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/fe1499c5-104b-415b-9316-501765f0ee7d)
<br>And we will export it into the assets/geckomodels/geo folder.
<br>
<br>The next thing is the **texture**.
<br>We can right click it and select Show in File Explorer, and it will show us where the texture is located.<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/c321ed75-3c9f-4770-ab7e-d9679161013f)
<br>You just need to copy it into the assets/geckomodels/textures/entity.
<br><br>Finally, we need to move the **animation file** to the assets/geckomodels/animations folder
<br>You can find it by right clicking one of the animations and selecting Properties<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/e689dcda-97e2-4b73-a9a7-d2a815de3c73)
<br>And here you will see the path to the animation file.<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/f0b5235a-4cac-47b8-afcc-ffb7df8a9aba)
<br>So you just need to copy this file into the assets/geckomodels/animations folder.
# Putting models into a mod (1.12.2 or 1.18.2)
Mods are distributed as .jar files which are based on .zip format. This means that you can unpack the mod as a regular .zip file.<br>
You need to 
- Extract geckolib jar file
- Put your .geo.json model file into assets/geckolib3/geo
- Put your .json animation file into assets/geckolib3/animations
- Put your texture file into assets/geckolib3/textures/model/entity
- Pack everything back as a **.zip** file
- Rename it to .jar file ignoring the warning
### WARNINGS:
- If you compress the mod back into a .rar or .7z or some other format, it will not work
- While packing, you should select all of the mod component folders (assets, META-INF, software, ...), and not the top level geckolib-forge-*** folder
- Don't leave the extracted geckolib folder in the mod folder. Remove it after repacking as it will cause crashes
# Packing and testing
Now you just need to compress assets and pack.mcmeta into a .zip file<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/19f0efbb-a0cc-408d-914e-d5d4f47b219d)
<br>Now put the .zip file into the .minecraft/resourcepacks folder and select it in the Minecraft resource pack menu<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/056be25c-e10c-4080-b3fe-a31ea7ffa1fd)
<br><br>
Congratulations!
<br>You have added your blockbench model to minecraft! 
<br>Now you will be able to select the model, the animation and the texture using the "Common use".<br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/2ae0c556-6558-44b3-88ca-c18f22545ffb)
<br>Here is the example resource pack we made in that tutorial<br>
[MyResourcePack.zip](https://github.com/Goodbird-git/CNPC-Gecko-Addon/files/14135552/MyResourcePack.zip)