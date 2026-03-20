This repository contains a commented python code for the OSPREY smart worksheet. 
The code is designed to function with minimal user editing. 
A triple hash (###) indicates a region of code where the user can change certain features, such as a question to be asked or a given answer.
Searching for ### is therefore the quickest way to edit the smart worksheet.
A sample lab script is also provided to support the practical session. 
Note, all image files contained in this repo are needed to be stored in the same folder as the code in order to the worksheet to correctly run. 

To run the code, the following packages must be installed: 
  pip install tk numpy cryptography pillow matplotlib reportlab statsmodels pyinstaller

The code can be compiled as an executable (.exe) file by running the following PyInstaller code:

  python -m PyInstaller --onefile --windowed --noconsole --add-data "Faraday.png;." --add-data "Qit.png;." --add-data "Randles.png;." --add-data "soton_logo.png;." --add-data "icon.ico;." --add-data "logo_small.png;." --add-data "logo_full.png;." --splash splash.png --icon=icon.ico OSPREY.py

The splash screen will, by default, be set to always appear over all other windows. This can be changed by editin the spec file that PyInstaller generates and setting always_on_top to False:
  splash=Splash(
      always_on_top=False
      )

[![DOI](https://zenodo.org/badge/958573980.svg)](https://doi.org/10.5281/zenodo.15125391)
