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
ICustomNpc:
```java
public void syncAnimationsFor(IPlayer player, AnimationBuilder builder);

public void syncAnimationsForAll(AnimationBuilder builder);
```
# Usage example
Comming soon