# New Methods
In order to control geckolib models, animation files, textures and default animations from scripts, some methods were added to ICustomNpc and IBlockScripted classes.  
```java
public void setGeckoModel(String model);

public void setGeckoTexture(String texture);

public void setGeckoAnimationFile(String animation);
```  
For the ICustomNpc class there are also methods to set idle and walk animations  
```java
public void setGeckoIdleAnimation(String animation);

public void setGeckoWalkAnimation(String animation);
```   
And for the IBlockScripted there is a method for setting its idle animation
```java
public void setGeckoIdleAnimation(String animation);
```
