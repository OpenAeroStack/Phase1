Phase 1 – ArduPilot SITL Setup and Execution

This phase focuses on setting up and running a Software-In-The-Loop (SITL) simulation using the ArduPilot platform.

1. Clone the ArduPilot Repository

First, create a working directory and clone the official ArduPilot source code.

cd phase1
git clone https://github.com/ArduPilot/ardupilot.git
cd ardupilot
git submodule update --init --recursive


After this step, the ArduPilot source tree will be available inside your phase1/ardupilot directory.

2. Install Required Dependencies

ArduPilot provides an automated installation script to install all required tools such as:

GCC toolchain

Python3 environment

MAVProxy

Required libraries for SITL

Run the following command:

Tools/environment_install/install-prereqs-ubuntu.sh -y


Then reload your shell profile to update environment variables:

source ~/.profile

3. Run the SITL Simulation

Navigate to the ArduCopter simulation directory and start the SITL instance.

cd ArduCopter
sim_vehicle.py -w -v ArduCopter --console --map

Explanation of command options

-w → Wipes previous simulation data

-v ArduCopter → Selects the Copter vehicle firmware

--console → Opens MAVProxy console

--map → Opens live map view
