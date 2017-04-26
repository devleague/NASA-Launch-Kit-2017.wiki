### Download and Install Anaconda
1. Visit https://www.continuum.io/downloads and download the appropriate Anaconda installer for your system.  Since we're using Python 3.x in the tutorial, download the Python 3.6 version.  The rest of these instructions are for macOS.  Click [here](https://docs.continuum.io/anaconda/install-windows) to view Windows instructions, [here](https://docs.continuum.io/anaconda/install-linux) for Linux instructions.
1. After the download completes, run the installer by following the [macOS graphical install](https://docs.continuum.io/anaconda/install-macos) section.  When prompted, select a folder to install the `anaconda` folder to (select your home folder for now).  Complete the installation without customization.
1. Now open a terminal and type `python --version`, and you should receive the following output: `Python 3.6.0 :: Anaconda 4.3.0 (x86_64)`.
1. If you don't see `Anaconda` or `Continuum Analytics, Inc.` in the output, you'll have to add the Anaconda executables folder to your environment's `PATH` variable, as follows: `PATH=$HOME/anaconda/bin:$PATH`.  Verify this with `echo $PATH` to see that the `~/anaconda/bin` folder is now listed first.  The Python binary executed on a Mac is determined by the first folder found in the `PATH` that contains a Python binary.  Note that if you close your terminal, you may have to repeat this step again in a new terminal window.
1. Repeat step 3 again to verify that Anaconda is now properly installed on your system.

### Access a Jupyter Notebook
1. Install the `seaborn` and `plotly` packages by typing these commands in your terminal as follows:
    ```
    conda install seaborn
    pip install plotly
    ```
1. Once the packages are installed, start a Jupyter Notebook server with the command `jupyter notebook`.  (The directory you run the command in doesn't matter - you can still navigate your file system with the web UI that Jupyter provides.)  A new tab is opened in your default browser at http://localhost:8888/tree (port 8888 is the default).  Note that if you run `jupyter notebook` again from any directory, Jupyter is smart enough to know which ports are in use and will run the server on the next available port.
1. Within the web UI, you can now access an existing Jupyter Notebook by clicking on a filename with the extension `.ipynb`.
1. Or you can create a new notebook by selecting New > Python 3 (under Notebooks).  It is named `Untitled.ipynb` by default and saved to the current directory that you have traveled to before clicking on New.
1. Now you can follow along with the tutorial notebook at https://github.com/devleague/NASA-Launch-Kit-2017/blob/master/Meteorite%20Visualizations%20with%20Python.ipynb.
1. When you're done making changes to a notebook, within the notebook, you'll want to click on File > Save and Checkpoint in the top left-hand corner.
1. And if you're done running the server, within the terminal window running the server, press `Ctrl+C` and you'll see `Shutdown this notebook server (y/[n])?` as output.  Enter `y` to shut down the server.