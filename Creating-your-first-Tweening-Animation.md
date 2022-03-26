This wiki page will walk you through creating a simple Tweening Animation that will move a GameObject to a certain position and then scale it.

# Creating a TweeningAnimation object

To create an Animatino you must first instatiate a Tweening Animation object, this can be done in the following way in your monobehaviour:

```cs
public class MyFirstAnimation : MonoBehaviour
{
    private void Start()
    {
        TweeningAnimation animation = new TweeningAnimation(this, gameObject);
    }
}
```

TweeningAnimation has a few different constructors but for now we will just pass this and gameObject. This will tell the animation to move the GameObject that our script is attached to.

# Adding a Move action to the animation

To make our GameObject move we can add a move action to our animation. This is done by simply calling move() on the animation object and passing a target position and a duration.

```cs
animation.move(new Vector3(10f, 10f, 10f), 2f);
```

This will move our GameObject to the position (10,10,10) over the duration of 2 seconds when we start our animation.

# Adding a Scale action to the animation

When our GameObject has reach (10,10,10) we want to scale it. Tweening Actions are grouped in sequences (see [[Structure of Animations|The-general-structure-of-Tweening-Animations]]). All actions in a sequence are executed at the same time and we don't want that right now, so we have to create a new sequence. This is done by simply calling then() on our animation object:

```cs
animation.then();
```

All actions we add from now on will be in a new sequence seperate from our move action.

Now we can add a scaling action by calling scale() on our animation, similar to how we added the move action before:

```cs
animation.scale(new Vector3(2f, 2f, 2f), 3f);
```

This will scale our GameObject to a scale of (2,2,2) over a period of 3 seconds after our GameObject has reached (10,10,10).

# Starting our animation

Now we want to start our animation and thankfully this is really simple all we have to do is call Start() on the animation object:

```cs
animation.Start();
```

And that's it! You have now created your first animation. Congratulations! Try reading some more wiki entries to learn more about what you can do with Hjijijing Tweening

# Chaining actions

Most methods on the TweeningAnimation object return the TweeningAnimation itself which means you can chain all the calls without having to put semicolons after each line. This means the code we have written in this tutorial can be condensed to:

```cs
new TweeningAnimation(this, gameObject)
        .move(new Vector3(10f, 10f, 10f), 2f)
        .then()
        .scale(new Vector3(2f, 2f, 2f), 3f)
        .Start();
```

This notation is not necessary to use, but it is less cluttered and thus this is the notation that will be used on most of the other pages on this wiki.