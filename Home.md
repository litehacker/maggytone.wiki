# Transfer Music Into Image
The idea of drawing music has wondered artists for a long time. It would answer to question similar to "_how to express music visually_" or how to swap between human senses. By the project of **MaggyTone** we try to express melody played on piano, considering tone, pressure, speed of play.

***

## How To Install Open CV
1. Download updated source files of [OpenCV](https://opencv.org/releases.html), unzip and [install-opencv.sh](https://github.com/litehacker/maggytone/blob/master/install-opencv.sh) script. 
2. By running script file you automatically install needed files for opencv. Run the following code:
* `chmod +x install-opencv.sh`
* `./install-opencv.sh`

In case if you install different version of the library please update the first line of version inside the instalation script.In order to compile with g++ you can you next command line: 
`g++ pkg-config --cflags opencv` example.cpp `pkg-config --libs opencv`

***

## Use Multi-threading (pole.cpp)
* As the name of the file says for itself, it draws pole coordinates of [heart curve](http://mathworld.wolfram.com/HeartCurve.html). Some variables of the function get updated by inputs from keyboard.
* In this file there are two threads working on `update_buffer()` and `draw()` functions. Those threads got named in main function, which join in the end. Buffer is a row of input which gets updated by `th_matrix_reader` thread and sets update flag. Another thread named `th_draw` is responsible for drawing independently whenever flag of updated buffer is `true`. As reading buffer is finished, flag gets set down by the thread. 
* Compile code with: 
* `g++ `pkg-config --cflags opencv` -o pole pole.cpp `pkg-config --libs opencv` -pthread`