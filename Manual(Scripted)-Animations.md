# New classes and methods
In order to control geckolib animations from scripts, you need to use a special class called AnimationBuilder.
<br>Here is the interface of this class<br>
```java
public class AnimationBuilder {

    public AnimationBuilder addAnimation(String animationName);

    public AnimationBuilder addRepeatingAnimation(String animationName, int timesToRepeat);

    public AnimationBuilder playOnce(String animationName);

    public AnimationBuilder loop(String animationName);

    public AnimationBuilder playAndHold(String animationName);

    public AnimationBuilder clearAnimations();
}
```
<br>This class uses Builder design pattern, so you can write chained calls like this<br>
```java
builder.playOnce("anim1").playOnce("anim2").playOnce("anim3").loop("anim4") ...
```
<br>For more convenient use, some useful methods were added to already existing CNPC API classes
<br>NpcAPI:
```java
public AnimationBuilder createAnimBuilder();
```
ICustomNpc, IBlockScripted:
```java
public void syncAnimationsFor(IPlayer player, AnimationBuilder builder);

public void syncAnimationsForAll(AnimationBuilder builder);
```
# Simple example
Making an NPC wave his hand when interacted 
```js
function interact(event){ //The script should be performed during interact
    var builder = event.API.createAnimBuilder() //We create an animation builder
    builder.playOnce("animation.custom_model.wave") //We add a wave animation into it
    event.npc.syncAnimationsFor(event.player, builder) //We synchronise the animation for the player, who interacted with the npc
}
```