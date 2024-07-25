# New classes and methods (before 1.20.1)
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

# New classes and methods (after 1.20.1)
In order to control geckolib animations from scripts, you need to use a special class called AnimationBuilder.
<br>Here is the interface of this class<br>
```java
public class RawAnimation {

    public RawAnimation thenPlay(String animationName);

    public RawAnimationr thenLoop(String animationName);

    public RawAnimation thenPlayAndHold(String animationName);

    public RawAnimation thenPlayXTimes(String animationName, int playCount);

    public RawAnimation thenWait(int ticks);

}
```
<br>This class uses Builder design pattern, so you can write chained calls like this<br>
```java
builder.thenPlay("anim1").thenPlay("anim2").thenPlay("anim3").thenLoop("anim4") ...
```
<br>For more convenient use, some useful methods were added to already existing CNPC API classes
<br>NpcAPI:
```java
public RawAnimation createAnimBuilder();
```
ICustomNpc, IBlockScripted:
```java
public void syncAnimationsFor(IPlayer player, RawAnimation builder);

public void syncAnimationsForAll(RawAnimation builder);
```
# Simple example
Making an NPC wave his hand when interacted 
```js
function interact(event){ //The script should be performed during interact
    var builder = event.API.createAnimBuilder() //We create an animation builder
    builder.thenPlay("animation.custom_model.wave") //We add a wave animation into it
    event.npc.syncAnimationsFor(event.player, builder) //We synchronise the animation for the player, who interacted with the npc
}
```