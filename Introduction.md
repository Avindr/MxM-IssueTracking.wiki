# 1.0 Introduction

This manual is intended to provide details on every feature of ‘Motion Matching for Unity’ (MxM). If you haven’t already, check out the [Quick Start Guide](https://docs.google.com/document/d/1EWlYWT4mFi9d895J6P7GBOeDQXM-HK5wjqgY3w9hu3w/edit?usp=sharing) first. There are also a number of [video tutorials](https://www.youtube.com/watch?v=hiWvExOyBgQ&list=PLV3KWwaS27WJqBeZCOVp1h5VKTshdrQrk) which supplement this manual.

## 1.1 Support
The best place for direct support is the ‘Motion Matching for Unity’ discord. Once you join, send me a private message with your asset store invoice number and I will give you ‘verified status’ where you can obtain the highest level of support. 

* [Discord](https://discord.gg/7aJB75k)
* [Unity Forum](https://forum.unity.com/threads/motion-matching-mxm-animation-system-for-unity-coming-soon.620713/)
* [Unity Connect](https://connect.unity.com/p/mxm-animation-system-wip)

Note: While I do provide some level of support on the Unity Forum, Unity Connect and through email, it may take me longer to respond through these channels. I highly recommend using the Discord instead.
1.2 Tutorials and Videos
There are several tutorials and videos available for MxM that supplement this manual. They are linked below:

* [Quick Start Guide](https://docs.google.com/document/d/1EWlYWT4mFi9d895J6P7GBOeDQXM-HK5wjqgY3w9hu3w/edit?usp=sharing)
* [Video Tutorials](https://www.youtube.com/watch?v=hiWvExOyBgQ&list=PLV3KWwaS27WJqBeZCOVp1h5VKTshdrQrk)

Note: Some video tutorials may be out of date. All tutorials are planned to be remade following beta.

## 1.3 Standalone Demo
A standalone demo is available to download and play. This shows some more advanced application of MxM in a full demo. The level and assets in the standalone demo are NOT included with MxM. The demo scene that ships with MxM is different.

The standalone demo can be downloaded for free here.

## 1.4 Who Is This Asset For
This asset is for anyone who wants to have fluid character animation in their games without the complex logic and rigidity of state machines. However, results may vary depending on your available resources animation data and coding ability. 

Studios with mocap capabilities and high animation bandwidth will reap the greatest benefits from this asset. Motion matching works best with lots of mocap data captured in a specific way. This does not mean it does not work with cut clips but the results may not be as good and there are some specific requirements.

Motion matching is also most powerful if you are able to code. As a minimum you need to be able to call functions and set parameters from the MxMAnimator component. However, if you want to make the most out of MxM you will need to be able to code a custom gameplay model to control your character and is able to predict its future based on player input with some degree of accuracy. MxM will try to match your gameplay future predictions but if the gameplay predictions are poor there is only so much MxM can do.
1.5 What is ‘Motion Matching for Unity’
‘Motion Matching for Unity’ (MxM) is a motion matching animation system that replaces traditional animation state machines such as mecanim in Unity. In essence it takes a series of inputs and outputs, and then chooses an animation pose each frame for the  character. At this high level, it is no different to mecanim. However, the magic comes with how it achieves this and the results.

Unlike mecanim, motion matching does not require an animation state machine with complex logic. You don’t have to define transitions and conditions or even cut clips from mocap.  In the simplest form, it takes the input from the player and the current animation pose, and it searches through all animation data to find the best point to jump to. Motion Matching jumps to any point in your animation database at any time in order to best match your desired motion while still providing fluid animation. 


_Figure 1.1 ‘No complex state machines’_

The end result is  a character with automatic turns, starts, stops, plants, accelerations, decelerations etc. without having to code complex logic like foot tracking. You never have to decide when a transition starts or ends, the system picks the best match for you. It doesn’t matter if you are half way through a step, it will still pick the best animation to do a plant or stop, balancing both fluidity and responsiveness.


_Figure 1.2 ‘Automatic starts, stops, turns and plants’_

Many people believe that motion matching can only be used for simple locomotion. This is completely false. If your gameplay code can predict a desired future then the motion matching system can match it. This along with a dedicated idle system, events system and tagging system makes motion matching very flexible to control animation for any kind of gameplay. 

_Figure 1.3 ‘MxMs Place in the animation pipeline’_

## 1.6 What Motion Matching is not
Motion Matching does not synthesis animation from nothing. The animations used by Motion Matching all come from a user defined set and it will never play any animation outside of this. The only variance that may occur from your animation data is the smoothing between jumps or user imposed procedural animations / IK.

MxM is not a gameplay controller. MxM’s job is to output an animation based on your gameplay and animation set. If you cannot code the gameplay to tell MxM what your future goal is then it won’t work. MxM comes with a very simple locomotion trajectory model for testing but you will likely want to create your own gameplay model. It is impossible for me to predict your gameplay, making it pointless to include gameplay code in MxM.

MxM does not handle IK or procedural animation. MxM generates an animation. Procedural animation and IK takes place after this step. As a result, IK solutions such as Unity’s default IK system, FinalIK or ‘Unity Animation Rigging’ work over the top of MxM out of the box just like they work with mecanim state machines. 

MxM is not a ‘Make Animation Button’, ‘Make Character Button’ or a ‘Make Game Button’!

## 1.7 Real World Examples
While motion matching is a relatively new technology, it has been around for a few years and some games have even shipped with it. Most notably ‘For Honor’ by Ubisoft, which was the first game to ever ship with motion matching. Since then a number of Ubisoft and EA Sports titles have shipped with motion matching systems. The soon to be released ‘The Last of Us 2’ also uses a motion matching system. 

‘Motion Matching for Unity’ is not affiliated with any of these projects or companies but is based on the techniques made public by Ubisoft in 2016. Motion matching is a recent evolution of gameplay animation and it is becoming very popular in the industry.

## 1.8 The LAW of Motion Matching
I previously stated that motion matching can be used to produce any kind of animation. This statement holds true provided you feed it with the correct inputs. The primary inputs being the animations themselves and the gameplay prediction model. 

Animations need to provide a decent range of coverage (to be discussed in detail later) and you may get poor results if you are missing transitions. 

MxM will try to best match your gameplay prediction model. However, if your prediction model is poor then the resultant animation will also be poor.

Therefore the law of Motion Matching is this:

**Trash In = Trash Out**
