# Requisites
To properly run BWS_Pycoscope the following needs to be installed on the machine:
* Python 2.7 Distribution: [Anaconda 2](https://www.anaconda.com/download/)
* Picoscope Drivers and SDK: [PicoSDK 10.6.12](https://www.picotech.com/downloads)
* Picoscope Python library bindings: [picosdk-python-examples](https://github.com/picotech/picosdk-python-examples)
* IDE (for developers): [Pycharm](https://www.jetbrains.com/pycharm/download/)

## Installing Picoscope Python library bindings:
After you have installed the PicoSDK driver package (see above), the Python installer must be executed. For this you need to first download [picosdk-python-examples](https://github.com/picotech/picosdk-python-examples) and execute `setup.py` on the Windows CMD as follows (note that Python environment variable must be previously set):

`python setup.py install`
