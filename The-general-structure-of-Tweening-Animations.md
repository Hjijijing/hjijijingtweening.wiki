This page will walk you through the general structure of tweening animations in Hjijijing Tweening.

The structure of Tweening Animations is shown in the figure below:

![Structure Diagram](https://user-images.githubusercontent.com/19995382/160251084-cc547436-0dd0-4df4-971f-b786236d5544.png)

A Tweening Animation can consist of one or more Tweening Sequences and each Tweening Sequence can consits of multiple Tweening Actions.

Tweening Actions can be simple actions such as moving, rotating or scaling a GameObject but there are also Tweening Actions that allow you to call a function or wait for a certain amount of time to pass. The different Tweening Actions will be explained on their own pages in this wiki.

All Tweening Actions in a Tweening Sequence are started at the same time. Once all Tweening Actions in a Sequence have finished the animation will move on to the next Sequence. When all Sequences are finished the animation is done.

