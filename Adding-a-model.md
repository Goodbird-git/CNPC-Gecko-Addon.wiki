# Goal
Let's suppose that we have a Geckolib Model in blockbench and we would like to use it on our NPC.
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/0ee7bf59-7a39-45d6-8a35-d2a5d6150f0c)
# Creating a resource pack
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
<br>Pack format should be 6 for 1.16.5 and 8 for 1.18.2
<br>In assets we need to create three folders <br>
![image](https://github.com/Goodbird-git/CNPC-Gecko-Addon/assets/80464896/7b382f11-cc9f-4ba0-8e7d-35c9dcb5fcdd)
<br>The first will contain animations, the second is for models and the third is for textures.
<br>In the texture one we should create a subfolder entity.
<br> The resource pack structure is done!
# Exporting blockbench model into the resource pack