## Installation and Activation of miniconda and the vmreact environment

1. Move (or save) the downloaded vmreact-master to your desktop

2. Open up a new terminal window and  enter: `cd ~/{HOME}/desktop/vmreact`

3. Run the miniconda and vmreact environment activation script by entering this: ``./activate_conda_env.sh``

> 3.1. installs miniconda in the pre-requirements directory  
> 3.2. installation of all required packages  
> 3.3. update conda to latest version  
> 3.4. creation of the vmreact environment through the "vmreact_miniconda_env.yaml" in pre-requirements  
> 3.5. running on setup.py to instsall the vmreact package  

4. Once installed, you should have the listed environment appear to the left of your computer name

_``**(vmreact)** [08.23.2018.00:10.USER]``_

***
* **Activating the vmreact environment:** 	``source activate vmreact``
* **Deactivation/Exiting the vmreact environment:** ``source deactivate``
