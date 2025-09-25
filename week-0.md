# installing the tools

* ## some system requirements:
6 GB RAM

50 GB HDD

Ubuntu 20.04 or higher

4 vCPU



# Resizing the Ubuntu window to fit the screen


    $ sudo apt update

    $ sudo apt install build-essential dkms linux-headers-$(uname -r)

    $ cd /media/spatha/VBox_GAs_7.1.8/

    $ ./autorun.sh


# Tools installations:

## yosys

    $ sudo apt-get update

    $ git clone https://github.com/YosysHQ/yosys.git

    $ cd yosys

    $ sudo apt install make               # If make is not installed

    $ sudo apt-get install build-essential clang bison flex \

    libreadline-dev gawk tcl-dev libffi-dev git \

    graphviz xdot pkg-config python3 libboost-system-dev \

    libboost-python-dev libboost-filesystem-dev zlib1g-dev

    $ make config-gcc

    Yosys build depends on a Git submodule called abc, which hasn't been initialized yet. You need to run the following command before 
    running make

    $ git submodule update --init --recursive

    $ make 

    $ sudo make install

![WhatsApp Image 2025-09-20 at 10 36 56 PM](https://github.com/user-attachments/assets/66de9f14-9ff6-426a-9eaf-2fa3edfd698d)


## gtkwave:
use this commands for installation

    $ sudo apt-get update
    $ sudo apt install gtkwave

## iverilog:
use this commands for installation

    $ sudo apt-get update
    $ sudo apt-get install iverilog

![WhatsApp Image 2025-09-20 at 10 51 51 PM](https://github.com/user-attachments/assets/ba98ee48-03b1-4ef2-bfd2-9b0376935d1f)

###  I tried with my laptop but my system does not download or access some files for installation, so i am now trying now on my smartphone using android.

###  I install termux and real vns in my mobile and trying to get tools 



### this is flow that i use for it



🔧 Step-by-step guide to install iverilog and gtkwave on Termux (Android)







## ✅ Prerequisites


Install Termux from F-Droid (recommended) or GitHub — avoid the Play Store version, it's outdated.

Open Termux and update packages:  pkg update && pkg upgrade






Install basic build tools:

pkg install git build-essential clang libffi-dev






## 🧠 Step 1: Install iverilog

This part is straightforward:   pkg install iverilog


You can test it afterward with:   iverilog -v


That should show the installed version.






## 🧠 Step 2: Install gtkwave



Here’s the trickier part: gtkwave is a GUI application, so it needs X11 (graphical environment) and can’t run directly in plain Termux 

terminal. But it can work if we use a VNC server.

We'll need:     gtk libraries

X11 environment

tigervnc (a VNC server)

a VNC viewer app (on your Android)





Let’s set this up:

🧱 Install dependencies for GUI apps

pkg install x11-repo

pkg install gtkwave tigervnc



Let me know if x11-repo gives you issues — sometimes it needs to be enabled with:

pkg install x11-repo







## 🔌 Step 3: Start VNC server

Start the VNC server:    vncserver :1


Set a password when prompted. This will launch a VNC session on display :1.






## 🔍 Step 4: Connect VNC Viewer (from Play Store or F-Droid)

Open the VNC Viewer app on Android.

Connect to: localhost:1 or 127.0.0.1:5901

You should see a Linux desktop environment.

Now you can open GTKWave from inside the Termux GUI session:

export DISPLAY=:1

gtkwave



✅ Summary

Tool	Installation in Termux	Notes    iverilog	

pkg install iverilog	CLI-based, easy to install

gtkwave	Needs x11-repo, tigervnc	GUI tool, needs VNC viewer








![WhatsApp Image 2025-09-20 at 11 04 26 PM](https://github.com/user-attachments/assets/caec665a-6869-453f-ae6e-6f1087a0aac7)

![WhatsApp Image 2025-09-20 at 11 04 25 PM (1)](https://github.com/user-attachments/assets/1155716e-0d1e-4da2-9f27-57385ca96a58)

![WhatsApp Image 2025-09-20 at 11 04 25 PM](https://github.com/user-attachments/assets/3ae79924-804a-4055-a3f9-52b280ad820e)

![WhatsApp Image 2025-09-20 at 11 04 24 PM (2)](https://github.com/user-attachments/assets/356a3c9c-bd1c-486d-8a3d-beb31d07fc55)

![WhatsApp Image 2025-09-20 at 11 04 24 PM (1)](https://github.com/user-attachments/assets/ace71f26-1866-4690-988b-a8bc095c8746)

![WhatsApp Image 2025-09-20 at 11 04 24 PM](https://github.com/user-attachments/assets/5a1d1911-0c73-45f0-a060-f14110493db6)

![WhatsApp Image 2025-09-20 at 11 04 23 PM (1)](https://github.com/user-attachments/assets/bc747048-44de-4086-8bfb-13cb38b45435)


![WhatsApp Image 2025-09-20 at 11 04 23 PM](https://github.com/user-attachments/assets/429ed755-4c8e-4fd7-b247-3e87e7d88d42)

![WhatsApp Image 2025-09-20 at 11 04 22 PM](https://github.com/user-attachments/assets/76e606be-9db5-4cb6-8f4e-1c1426d934a7)

