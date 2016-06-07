This demo allows a user to issue natural language commands via a command line interface. The output is text printed out to the Terminal or Command Prompt, informing the user of what actions have been taken, such as:

`>> Robot1, move to the big red box!`  
`FED1_ProblemSolver: robot1_instance is moving to (6.0, 6.0, 0.0)`

The same Robot Problem Solver that's used in the text demo can be used for the Morse/ROS demos -- just with different API calls. 

# System Requirements

This demo has the same requirements as the [ecg-framework-code](https://github.com/icsi-berkeley/ecg_framework_code/wiki/Scripts#system-requirements). Follow the guidelines there (including downloading the other ECG repositories, such as ecg_grammars), and once you've installed the dependencies, you can proceed.

# Setup and Install

To download the ecg_robot_code repository, clone it in the same directory as ecg_framework_code and ecg_grammars:

`git clone https://github.com/icsi-berkeley/ecg_robot_code`

This repository contains **app** versions of the various **core** components in the framework (details on the "core" code can be found [here](https://github.com/icsi-berkeley/ecg_framework_code/wiki)). 

# Initializing the Analyzer

Like ecg_framework_code, there is a bash script called `analyzer.sh`. Also like ecg_framework_code, it assumes the ecg_grammars repository is installed in the same directory, adjacent to ecg_robot_code. Unlike the framework version, however, this initializes the ECG Analyzer with the `compRobots` grammar. The `compRobots` grammar is distinct from the `research` grammar because it: 1) contains vocabulary specific to the robot application, and 2) imports more of the inactive packages defined in "core".

Run the Analyzer with the following command:

`./analyzer.sh`

Note that by default, the Jython command to run the Analyzer looks like this:

`jython -m analyzer ../ecg_grammars/compRobots.prefs`

Depending on your computer's processing power, you might need to run a variant of the command (also found in `analyzer.sh`), which allocates virtual memory to the Jython process:

`jython -J-Xmx4g -m analyzer ../ecg_grammars/compRobots.prefs`

You can change the number in the command to change how much memory you allocate, but beware that allocating too much of your machine's memory resources could affect the behavior of other applications.

# Initializing the Text-Based System

Once the Analyzer is running, you can start the text-based system by running:

`./setup.sh`

This initializes the following Agents:  
1. Robot Problem Solver: receives n-tuple, solves problem  
2. UI-Agent: receives text, produces n-tuple with help from Analyzer and Specializer (also sets up a proxy connection to the localhost on which the Analyzer runs)  
3. Text-Agent: prompts user for input, sends text to UI-Agent  

If all goes well, you should be prompted with the following screen:

`./setup.sh`  
`>`

# Using the System

Without a visualization of the simulated world, the demo is not as rich as the [Morse demo](https://github.com/icsi-berkeley/ecg_robot_code/wiki/Tutorial:-Morse-Demo). However, the user can still issue commands, assert information, and also query information about the six boxes (box1-box6) that exist in the world. World information is contained in a hard-coded [JSON world model](https://github.com/icsi-berkeley/ecg_robot_code/blob/master/src/main/robots/mock/world.json), which is used to produce the Problem Solver's context model. 

## Queries

An interesting first query can be asking about the locations of various objects. Objects can be referenced either by their proper name, such as...

`where is box1?`  
`FED1_ProblemSolver: the position of the Box1 is (6.0, 6.0, 0.0).`

...Or by a description, such as:

`where is the big red box?`  
`FED1_ProblemSolver: the position of the red box is (6.0, 6.0, 0.0).`

Both questions are actually about the same object, but the reply is tailored to the input language.