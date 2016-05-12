# A User Manual
## Pre-requisites
In order to use the system, the following is required:
1. Visual Studio 15 or newer
2. OpenCV 3.0 or newer
3. Dlib 18.18 or newer
4. Boost 1.58.0 or newer
5. CK+ dataset
6. Windows 7 or newer
The system might run with older versions of said software, however, that is not guaranteed.
Using the System
To use the pre-compiled system, just run the executable. A console window will open up and you will be asked whether you would like to load the pre-processed dataset. The pre-processed dataset is stored in save.txt in the same folder as the executable.
Dataset The dataset itself resides in .\dataset\ and follows a specific directory structure. Firstly, it contains 2 folders – images and labels. Each of those contains a list of corresponding folders named S*** where *** is the number of the subject. Each subject (S***) folder contains folders containing image sequences or a label of a particular expression (e.g. \dataset\images\S032\005\ S032_005_00000001.png through to
\dataset\images\S032\005\S032_005_00000015.png whereas the corresponding label is stored in \dataset\labels\S032\005\S032_005_00000016_emotion.txt).
The CK+ dataset was used for the development of this software, which can be obtained from http://www.consortium.ri.cmu.edu/ckagree/
Classification models
After the dataset has been loaded, the software will prompt you for each of the classification algorithms whether you would like to train the model or load it from the corresponding XML file (stored in the same folder as the executable).
Live testing
Once everything is loaded a window with a transparent background will pop up. This window acts as a viewfinder. First, you have to select a neutral face and press the “N” key.
After that you can select an image containing a facial expression and press “Spacebar”. The result will be displayed in the console.
Alongside the console output the both pre-processed faces will be visible in separate windows, as well as, overlapped.
