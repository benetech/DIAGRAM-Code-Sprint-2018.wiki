# The Problem
Reading math can be particularly challenging for dyslexic students, especially spatially organized equations (fraction bars, exponents, etc…). 

# The Project in a nutshell
We will build a browser-based solution that display math equations and reads them aloud via text-to-speech with synchronized highlighting of the part being read, karaoke-style.

This will be an experimental approach and we'll iterate in search of a succesful user experience. Educators and students with experience with dyslexia could provide valuable feedback and guide the approach of the project.

The project doesn't have to involve very advanced math, so no worries if you’re not a math wiz :slightly_smiling_face:

This would also be an opportunity to experiment with higher quality text-to-speech reading of math equations, including control of prosody (pause, volume, pitch, intensity) using SSML (if you're into that sort of thing).

At the end of the project, we will have authored some simple content (tutorial on solving quadratic equations?) that will be easier for dyslexic students to access.

# Work In Progress
MathLive is a Javascript library providing editable math equations (used by Benetech MathShare). It already has some text to speech abilities, but it could be enhanced to provide higher quality speech using a neural-net based speech synthesizer such as the one from Amazon, as well as synchronized highlighting.

There's a basic example of [karaoke style reading](http://mathlive.io/0.25a/examples/speech/) with [source code](https://github.com/arnog/mathlive/tree/master/examples/speech).

# Team
* Arno Gourdol (Lead, dev)
* Web developer
* Designer
* Educator/student
