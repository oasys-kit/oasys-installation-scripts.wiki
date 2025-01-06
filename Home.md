# IMPORTANT COMMUNICATION (20 December 2023)

In all supported OSs, on December 20th 2023 morning, OASYS suddenly failed to start. In Linux and Windows, an error message was visible with the last two lines as follow:

`if MAX_VERSION[dist.project_name] is None: return True`

`KeyError: 'SciPy'`

This is due to a modification made to/by the Python Package Index, where all the OASYS libraries are stored.
OASYS must be reinstalled:

**Linux:** open a terminal, type `~/miniconda3/bin/python -m pip install oasys1 –upgrade`

**Windows:**  open a Miniconda3 prompt (Start Menu->Anaconda3->Anaconda Prompt (miniconda3)), type `python -m pip install oasys1 –upgrade`

**Mac:** download the app from our [website](https://github.com/oasys-kit/oasys-installation-scripts/wiki/Install-Oasys-in-MacOS) and replace your current one

or

open a terminal and type: `/Applications/Oasys1.3.app/Contents/MacOS/PythonApp -m pip install oasys1 --upgrade`






## Install Oasys in your System 

This wiki contains instructions to install Oasys in your system:

- **Mac Users:** Follow the instructions [here](https://github.com/oasys-kit/oasys-installation-scripts/wiki/Install-Oasys-in-MacOS)

- **Linux Users:** Follow the instructions [here](https://github.com/oasys-kit/oasys-installation-scripts/wiki/Install-Oasys-in-Linux)

- **Windows Users:** Follow the instructions [here](https://github.com/oasys-kit/oasys-installation-scripts/wiki/Install-Oasys-in-Windows-10%E2%80%9011)

- **Docker Users:** Follow the instructions [here](https://github.com/oasys-kit/oasys-installation-scripts/wiki/Use-Docker-Oasys-container)

&nbsp;

![Oasys_image](https://user-images.githubusercontent.com/6713598/72022315-b9cb8600-3235-11ea-9ea1-869e97097b0f.png)
