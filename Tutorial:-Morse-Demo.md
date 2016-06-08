Sean Trott
contact: <seantrott@icsi.berkeley.edu>

***

We integrated our [NLU system](https://github.com/icsi-berkeley/ecg_homepage/wiki) with the [Morse Robotics Simulator](https://www.openrobots.org/morse/doc/stable/morse.html) to create a simulated robot that can be controlled with input language. See this [video link](https://www.youtube.com/watch?v=mffl4-FqZaU) for a compilation.

If you haven't already, read the tutorial on the [text-based demo](https://github.com/icsi-berkeley/ecg_robot_code/wiki/Tutorial:-Text-Based-Demo) to familiarize yourself with the system. Once you've done that, you can move onto the instructions below.

***


# Install MORSE

Step one is installing Morse. Check out the [instructions here](https://github.com/icsi-berkeley/ecg_robot_code/wiki/Installing-Morse). 


# Initialize the Analyzer

If you've done the text-based tutorial, this will already be familiar to you. Follow the exact same [instructions here](https://github.com/icsi-berkeley/ecg_robot_code/wiki/Tutorial:-Text-Based-Demo#initializing-the-analyzer). 

# Initializing Morse/Blender

If you have Blender and Morse installed, you can run the Morse simulator, which allows you to view the robot’s actions. We've included a bash script, `morse.sh`, which exports the `MORSE_BLENDER` variable and then initializes the default Morse "scene", found in `src/main/robots/morse/scene.py`. 

Note that before you run the script, you'll probably need to change the `export MORSE_BLENDER` line to reflect whichever path on your computer you've installed Blender in. Be sure to point to the executable, found in the “package contents”, not just the Application (as shown in the command below). For example, if {CUSTOM_PATH} represents the path of your "Blender" folder, you would change the command to look like this:

`export MORSE_BLENDER={CUSTOM_PATH}/Blender/blender.app/Contents/MacOS/blender`

Then, run the bash script with the following command:

`sh morse.sh`  
OR  
`./morse.sh`

This script runs the Morse "scene" with the following command:

`morse run src/main/morse/scene.py`

You can either run the bash script, or run the commands within it manually. If everything is installed correctly, you should see a graphics simulator with two robots and multiple colored boxes.

