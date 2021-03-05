## **Specific Support for Unique Challenges**

*...passing on experiential wisdom*🤦


## **CLUSTERING** 

The clustering needs to be updated to include the text complexity and the illustration complexity scores. It also needs to be updated so that if there are fewer than 4 users clustered together, it needs to either take an old submission from a DB. Currently, it duplicates another submission from that cohort and does not attach it to an actual user. The problem with this is that the stories have to be transcribed again, and when using Google Cloud Vision that costs more money.

## **Chrome Driver, Selenium, and WSL** 
There are images hidden inside a table on the Artsonia.com website that can be seen but not accessed using Beautiful Soup alone.  To overcome this obstacle, I need to use a python package, Selenium, to automates the Chrome web browser.  Married with Beautiful Soup, I should be able to dig through hidden tables and collect the images and data labels needed to train our model.

I have a Linux subsystem, Ubuntu, that runs as WSL.  I combine the following resources to install the Selenium Server on my machine.  The chrome web driver executable file must be available in the PATH.  Because I have a Windows machine, I need to place this executable in the same directory as my python script instead of my CWD.

There is a significant difference between PATH and Classpath.  PATH is an environment variable the operating system uses to find the executables.  Classpath is an environment variable the Java compiler uses to find the path of classes.  For example, in Python, we give the following command to temporarily change the PATH or the environment variable for the Python version we are using.



The PATH is the system variable that your operating system uses to locate needed executables from the command line or terminal window. We can set the PATH system variable using the System Utility in the Control Panel on Windows or in your shell's startup file on Linux.  Because I have a Windows system with a Linux subsystem (WSL), I have to set PATH variables in both locations when the installers do not automatically do so.

I find the google chrome executable and set the environment variable PATH in my Windows control panel.



Inside the WSL command-line interface, I then open my .bashrc file and add the same PATH as a browser, just as you would for firefox.



The final step is to set the PATH inside the notebook to specify how to navigate to the file through the WSL.  It is unclear why this solution is not working, and I continue to receive the ‘executable not found in PATH’ error.  

Examples are documented in the notebook and my blogpost.
