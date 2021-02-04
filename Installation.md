## From scratch (no Python):

### Mac:

**Note: this tutorial is written for macOS Catalina. There may be small differences if you are using an older OS.**

Mac OS X comes with Python 2.7 pre-installed. However, for this software Python 3.7 is needed. <sup>[1](#myfootnote1)</sup>

Here's a step-by-step for installing Python 3.* and Homebrew, the developer-preferred package manager, onto Mac OS X<sup>[1](#myfootnote1)</sup>: 
1. Download and install [OSX-GCC-Installer](https://github.com/not-kennethreitz/osx-gcc-installer#readme) (Only if Xcode is not already installed).

2. Open Terminal, install Homebrew:

    `$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` 

3. Insert the Homebrew directory at the top of your PATH environmental variable by adding the following line at the bottom of your `~/.profile` file:

    `export PATH="/usr/local/opt/python/libexec/bin:$PATH"`

4. Install Python 3 by running the following line in your Terminal:

    `brew install python`

5. Homebrew will automatically install `pip`, a robust package manager specifically for Python, but does not include any Virtual Environment managers. Next, install the virtual environment manager, Conda, instructions [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html). We recommend installing the minimal version, Miniconda, for the purposes of this project. 

6. The database runs via MySQL, version 5.7. Install MySQL 5.7 through Homebrew by running in Terminal: 

    `brew install mysql@5.7`

     > Homebrew has features which allow MySQL to work on macOS in a more Linux-like way. To use these features, run:

    `brew tap homebrew/services`

     > Load and start the MySQL server:

    `brew services start mysql@5.7`

     > Check that the server is running:

    `brew services list`

     > Link the brew installation of MySQL to any other pre-existing installations:

    `brew link --force mysql@5.7`

     > Verify the installation by checking the version:

    `mysql -V`

     If you're having issues with the installation here, check out some common troubleshooting issues [here](https://github.com/mackelab/DeepHumanVision_deploy/wiki/Troubleshooting#mysql-issues).

6. Create a new environment by running the following line in your Terminal:

    `conda create --name dhv python=3.7`

     and activate the new environment by entering:

     `conda activate dhv`

     Now, you can mess with the packages in the virtual environment without affecting others on your machine. 

7. Within the `dhv` environment, install git via:

     `conda install -c anaconda git`

8. Clone the DHV_deploy package:  

     `git clone https://github.com/mackelab/DeepHumanVision_deploy.git`

9. Navigate to the DeepHumanVision_deploy directory and install the required packages:

     `pip install -r requirements.txt`

10. Go to the top-level folder DeepHumanVision_deploy and install the package itself

     `pip install -e .`

11. Download and install docker [here](https://www.docker.com/get-started) (for Mac, Docker Desktop includes Docker Compose). Test the installation by running the following line in Terminal: 

     `docker run --rm hello-world`

12. From within the DHV_deploy top level (`/home/user/../DeepHumanVision_deploy/`), set up the datajoint database by running the following command in Terminal:

     `sudo docker-compose up -d`

     then, test the mysql build by entering: 

     `mysql -h 127.0.0.1 -u root -P 3306`

    If either of the above commands do not work, please refer to [common mysql errors.](https://github.com/mackelab/DeepHumanVision_deploy/wiki/Troubleshooting#mysql-issues)

13. To launch Jupyter Lab (an interactive programming interface, learn more [here](https://jupyter.org/about), run:

    `jupyter lab`

    This command should launch a programming console within your default browser. Within the file browser of Jupyter, navigate to the top-level of the DHV_deploy directory. 

13. Re-configure the PATH_TO_REPO variable in DeepHumanVision_deploy/database/config.py to the path leading to the directory where DHV_deploy is installed. 

    Set the variable to:

    `PATH_TO_REPO = your/local/installation/of/DHV_deply`

    and save the file. 

14. Within Jupyter, open the notebook database/database_set_up.ipynb (notebooks are a mix of executable code and markdown).

    Execute the first cell of code (with the imports) via selecting it and hitting `Shift + Crtl` or via the drop-down menu. 

    You will be prompted for your database username and password. These are pre-set by MySQL. Enter: 
    
    > `Please enter DataJoint username:  root`

    > `Please enter DataJoint password:` (enter nothing; pressing enter to skip)

    The output should be: 

    `Connecting root@localhost:3306`

    Now, you can get the database up and running by executing the remaining code cells in order. Once completed, the database will be up and functional! 
    
### Linux (currently support Ubuntu & Fedora):

1. Instructions for installing Python3 via command line are available for the various Linux distributions [here.](https://docs.python-guide.org/starting/install3/linux/)

2. Next, install the virtual environment manager, Conda, instructions [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html). We recommend installing the minimal version, Miniconda, for the purposes of this project. 

3. Create a new environment by running the following line in your Terminal:

`conda create --name dhv python=3.7`

and activate the new environment by entering:

`conda activate dhv`

Now, you can mess with the packages in the virtual environment without affecting others on your machine. 

4. Within the `dhv` environment, install git via:

`conda install -c anaconda git`

5. Clone the DHV_deploy package:  

`git clone https://github.com/mackelab/DeepHumanVision_deploy.git`

6. Navigate to the DeepHumanVision_deploy directory and install the required packages:

`pip install -r requirements_pip.txt`

7. Go to the top-level folder DeepHumanVision_deploy and install the package itself

`pip install -e .`

8. Install docker via Command Line [here](https://docs.docker.com/engine/install/), followed by docker compose, [here](https://docs.docker.com/compose/install/). 

9. Install mysql:

    `sudo apt install mysql-client-core-8.0` (Ubuntu version 8.0.21 - 20.04.4)

9. After checking that docker and docker-compose are installed correctly, set up the datajoint database by running the following command in Terminal:

`sudo docker-compose up -d`

then, test the mysql build by entering: 

`mysql -h 127.0.0.1 -u root -P 3306`

If either of the above commands do not work, please refer to [common mysql errors.](https://github.com/mackelab/DeepHumanVision_deploy/wiki/Troubleshooting#mysql-issues)

10. Re-configure the PATH_TO_REPO variable in DeepHumanVision_deploy/database/config.py to the path leading to the directory where DHV_deploy is installed. 

11. Run database/database_set_up.ipynb to fill the database with mock data. 

12. Finished??



***

References:
* <a name="myfootnote1">1</a>: https://docs.python-guide.org/starting/install3/osx/