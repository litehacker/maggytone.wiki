# Transfer Music Into Image
The idea of drawing music has wondered artists for a long time. It would answer to question similar to "_how to express music visually_" or how to swap between human senses. By the project of **MaggyTone** we try to express melody played on piano, considering tone, pressure, speed of play.

***

# How To Install Open CV
1. Download updated source files of [OpenCV](https://opencv.org/releases.html), unzip and [install-opencv.sh](https://github.com/litehacker/maggytone/blob/master/install-opencv.sh) script. 
1. By running script file you automatically install needed files for opencv. Run the following code:
* `chmod +x install-opencv.sh`
* `./install-opencv.sh`

In case if you install different version of the library please update the first line of version inside the instalation script.In order to compile with g++ you can you next command line: 
g++ `pkg-config --cflags opencv` example.cpp `pkg-config --libs opencv`