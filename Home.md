# Video demo of data-driven unit testing in C#

This repo holds the source code for the video demo [here.](https://youtu.be/vCd9sc2jTsk) 

It is not the whole Visual Studio solution, just those parts needed to illustrate the "standard" and data driven approaches. However, I will try to help you with any problems if you post a comment on the video page. 

_For anyone asking, "Why do you not just include the solution in the repo?", I COULD give you a fish... but I'd rather give you a fishing ROD_


***
### Problem: "The type is 'DataRow' defined in an assembly that is not referenced..."
[[/images/SystemDataProblems.png|Comment]]

### Solution

In fact, the build error gives a pretty good clue to the missing piece - it is telling you that you need to include System.Data in your references:

[[/images/SystemDataProblems02.png|Comment]]

So if you open up References, you see this (or something like it, as I am guessing how your Solution looks). That is, there is no reference to System.Data:

[[/images/SystemDataProblems03.png|Comment]]

Let's change that (References/right click/Add Reference):

[[/images/SystemDataProblems04.png|Comment]]

Your references should now look like this:

[[/images/SystemDataProblems05.png|Comment]]

Having made that change, your Solution should now build:

[[/images/SystemDataProblems06.png|Comment]]

, and once you have fixed the (deliberate) errors in the test data, you should get 3 green passes:

[[/images/SystemDataProblems07.png|Comment]]

### HTH

***




