Easing functions are functions that alter the rate of change of your animation and they can be used to make your animations look more natural.

Hjijijing's Tweening has a bunch of built-in tweening functions that can be accessed through the Easing class. The default Easing for all animations is Easing.Linear which gives a linear interpolation when animating. All of the built-in Easing functions can be seen on [this website](https://easings.net/).

The easing of an animation can be changed in many ways and can be changed for single actions or for the entire animation.

# Changing Easing through the constructor

When you create a TweeningAnimation you can pass an Easing function to the constructor:

```cs
public class MyFirstAnimation : MonoBehaviour
{
    private void Start()
    {
        new TweeningAnimation(this, gameObject, Easing.easeInOutSine);
    }
}
```

When you pass an Easing in the constructor the easing will automatically be applied to every tweening action that you add to the animation.

# Changing easing with SetEasing(Easing)

Calling the SetEasing() function on the TweeningAnimation object will set the easing of the tweening action that was last added to the animation:

```cs
new TweeningAnimation(this, gameObject)
        .move(new Vector3(1, 1, 1), 2f) //Will use default easing (linear)
        .scale(new Vector3(2, 2, 2), 2f) //Will use easeInOutSine because of the line below
        .SetEasing(Easing.easeInOutSine);
```
