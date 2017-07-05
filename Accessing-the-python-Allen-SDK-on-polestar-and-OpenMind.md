# Setting up access to the Allen SDK on Polestar/OpenMind

Below are instructions for setting up how to access the python Allen SDK on MIT's computer systems: Polestar and Openmind. 

## Accessing the Allen SDK on OpenMind (and polestar?)

1. Install Anaconda
* Change into your directory (e.g. /home/<user_name>)
* Download the Anaconda installation script: 
    `curl -LO https://repo.continuum.io/archive/Anaconda2-4.4.0-Linux-x86_64.sh`
* Run the script: 
    `bash Anaconda2-4.4.0-Linux-x86_64.sh`
should be automatically installed as 
    `/home/xf15/Anaconda2`
* When it asks if it should add the Anaconda path to your PATH variable in ~/.bashrc, say yes. This will give you access to Anaconda regardless of which Openmind environment you are using. If you say no, you will have to add it to your path variable somewhere else.
* Finish by deleting the Anaconda installation script:
    `rm Anaconda2-4.4.0-Linux-x86_64.sh`
2. Make the changes to ~/.bashrc effective:
 `source ~/.bashrc`
3. In your root environment, install the newest version of AllenSDK-0.13.2:
    `pip install allensdk`

(reference: https://github.mit.edu/MGHPCC/OpenMind/issues/1333)


## Using the Allen SDK

Log on to one of the OpenMind using 
If using polestar: 

To start the spyder IDE from the prompt type: `spyder &`






