Here is a way to modify the AllenSDK to see how it is working, so that we can create a MATLAB version. Note, this might not be the best way to do things, but it seems like it works. 

1) Download allenSDK from github https://github.com/AllenInstitute/AllenSDK.git . Save the SDK as allenSDK-modified in a separate directory (the allenSDK should originally be called allenSDK-master when you get it from gitHub). 

2) Install the copy you want to modify using: `pip install -e allenSDK-modified`

3) Go into allenSDK-modified/ directory and type python setup.py develop

4) Make any changes you want to the SDK

5) Once the changes have been made, use control-D to restart Python and then import the allenSDK package for the changes to take effect. 


