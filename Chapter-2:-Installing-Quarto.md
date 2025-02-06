# Installation process
Before you can start using Quarto, you will need to install it on your system. In this chapter, we'll describe what you will need to do to prepare your system for using Quarto.

## 2.1. Installation of dependencies
If you wish to use Quarto in combination of either R or Python, you first need to verify that the programming language and a code editor are installed. For R, we recommend the installation of Rstudio, and for Python an editor such as Visual Studio Code and/or Jupyter, as these editors have built-in support for Quarto file editing.

### 2.1.1 Installing R/Rstudio
#### 2.1.1.1 ZHAW Devices
* On ZHAW devices, you can install R and Rstudio through the softwarecenter:
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_001_Rstudio.png]]
* Make sure to first install R, and only then Rstudio.

#### 2.1.1.2 Personal devices
* To configure a personal device, you can install R by downloading the correct install from the cran (Comprehensive R Archive Network) website [here](https://cran.rstudio.com/). Be sure to select the appropriate version for your operating system.
* Then, you can download the installer for Rstudio from [this site](https://posit.co/download/rstudio-desktop/), and run it. 

### 2.1.2 Installing Python and Python editor

#### 2.1.2.1 ZHAW Devices
* On ZHAW Devices, you can again install Python via the software center.
* It is possible to install either a stand-alone version of Python, or the Anaconda package, which comes with a suite of tools.
* We recommend using the latter (Anaconda) approach, as both Visual Studio Code and Jupyter will be installed along with it.
[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_002_Python.png]]

#### 2.1.2.2 Personal devices
* Also for personal devices, we recommend to install Anaconda, as it comes with Jupyter and Visual Studio code included. The instructions for your device can be found under the [following link](https://docs.anaconda.com/anaconda/install/).
* Should you prefer, you can also install the stand-alone version of Python [here](https://www.python.org/downloads/), and then install Visual Studio Code from the [following link](https://code.visualstudio.com/download), and/or Jupyter from [this link](https://jupyter.org/install).
* Note that for many devices (especially Unix based systems), a version of Python may already be installed. To check whether Python is already installed, you can run the following code in your terminal/PowerShell:
`python --version`

## 2.2 Installing Quarto
There are two approaches that you can use for installing Quarto:

1. Installing the CLI (command line interface): this option will allow you to use Quarto from the command line (PowerShell for Windows; terminal for Linux/Mac).
1. Installing the package for your preferred statistical/data analysis software: this option allows you to use Quarto directly using your preferred statistical/data analysis software. 

Both methods have different advantages. Installing Quarto for your preferred data analysis language (R, Python) will allow you to start working immediately with Quarto for that programming language, but it may not be available for other programming languages. Nonetheless, we generally recommend this approach, as it will be the most straightforward method to start using Quarto for you work. Installing the Quarto command line interface will make it generally available on your system, but you may still need to install or configure specific packages for your preferred programming language. Both installation processes are described below.

### 2.2.1 Installing Quarto for your preferred programming language

#### 2.2.1.1 R
* To install Quarto for R, open Rstudio, and run the following line of code:
`install.packagges("quarto")`
* Afterwards, you can load the package using the code:
`library(quarto)`
* Note that for the templates we included in these materials, you may need to install some additional R packages, including Rshiny, and tidyverse.

#### 2.2.1.2 Python
* To install Quarto for Python, you need to use the appropriate code, depending on whether you used the stand-alone or Anaconda installer
    * For Anaconda, open your terminal/Powershell, and use the code:
`conda install conda-forge::r-quarto`
    * For the stand-alone Python installation, open your terminal/Powershell, and use the code:
`pip install quarto`
* After the installation has been completed, you can load the package by open a python script, and using the code:
`import quarto`
* Note that for some of the templates in Chapter 6, you may need to install some additional Python packages, including pandas, seaborn, matplotlib, and shiny.
* If you are working with Visual Studio Code, you will need to search for the Quarto extension (in the extensions tab on the left side of the screen), and install it as well:

[[https://github.com/ZHAW-Services-Research-Data/Introduction-to-Quarto/blob/main/images/Image_038_VSC.png]]

### 2.2.2 Installing Quarto CLI
* To install the CLI, you can navigate to [this page](https://quarto.org/docs/get-started/), download the appropriate installer for your system, and run it. 
* Note that for ZHAW devices, you may need additional admin rights to install Quarto this way (these can be requested through the Software center).


