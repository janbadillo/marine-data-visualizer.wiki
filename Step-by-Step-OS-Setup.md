# Step by Step OS Setup


## Install the initial image

If you wish to customize the OS to your liking or simply do not wish to use the provided image, here is a step by step guide to create an OS with the minimum amount of required dependencies.



Firstly, you must download the first file from the link that matches your system to ensure your code can work with the BlueRobotics Navigator:

For these images, we strongly recommend to use Raspberry Pi Imager and set your desired SSH options.

[32 Bits](https://downloads.raspberrypi.com/raspios_lite_armhf/images/raspios_lite_armhf-2023-02-22/) [64 Bits](https://downloads.raspberrypi.com/raspios_lite_arm64/images/raspios_lite_arm64-2023-02-22/)


Note: These images and instructions are provided from [BlueRobotic's Navigator-Lib Repository](https://github.com/bluerobotics/navigator-lib)


## Connect to your Raspberry Pi


Using a program such as [PuTTY](https://www.putty.org/) connect to the raspberry pi using the hostname, username, and password you set up with Raspberry Pi Imager. If you did not set any, then use the following parameters:

hostname: raspberrypi.local
username: pi
password: raspberry

![image](https://github.com/user-attachments/assets/413ebde7-e216-401c-8376-0e6d37669755)

## Install the initial dependencies

You can copy and paste the following commands into the terminal:

`sudo su -c 'curl -fsSL https://raw.githubusercontent.com/bluerobotics/blueos-docker/master/install/boards/configure_board.sh | bash'
sudo reboot`


The system will reboot, so you must repeat the SSH process to connect again. 

## Once you are connected again, you can begin writing your own code, or clone the repository using

`git clone https://github.com/janbadillo/marine-data-visualizer`

If you wish to use the repository, the main code requires some dependencies in order to work. You can work them out yourself as the program will tell you what dependency is missing when you try to run it. Here is a list:

* numpy
* pydrive
* pydrive2
* bluerobotics-ping
* bluerobotics_navigator
* pyserial

## Google Drive dependencies

For the Google Drive integration to work, you must include a json file you can obtain from your Google Cloud page. 


The way the page works is it is currently connected to a placeholder Google Account, ideally, you would replace this to be connected to yours. In that same google account, you must follow the instructions to create a service account. The JSON you must download from this section:


IAM & Admin -> Service Account -> Keys -> Add Key

Please look up a tutorial or contact us if you are unsure.

Once you have the JSON you must place it in the rpi/scripts folder and modify the code such that the placeholder service account is replaced with your own. 


Assuming everything is fine, the code should automatically upload to this service account. A Service Account is different from a personal account, you cant log in to it as a normal user. A workaround is to create a folder, share it to your service account, and modify the code to use said folder. Now, you can view it on your personal account. 




As this can be complicated to setup for a normal user, please contact me via Discord:

BlightZz




















