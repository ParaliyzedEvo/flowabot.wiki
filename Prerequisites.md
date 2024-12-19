- Setting up wsl on your machine
    - 
    - Step 1: Going to BIOS
        - Check if your PC (specifically your motherboard and CPU) supports virtualization, if not, you may have to run Linux on a virtual machine and go to the [official guide](https://github.com/respektive/flowabot?tab=readme-ov-file#Installation) on how to download flowabot on linux. But if your PC can run virtualization, we can move on to the next steps.
        - Restart and go into bios and enable virtualization somewhere in your bios (can't tell you exactly where as people have different motherboards

    - Step 2a: Enabling windows features on home edition via powershell (see step 2b if your running a pro edition of windows)
        - Go into powershell as admin and run this to enable wsl 'Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux'
        - Enable Virtual Machine Platform via 'Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform'
        - Enable Hyper-V via 'Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All'
        - Enable Windows Hypervisor Platform via 'Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform'
        - Once done installing those features, restart pc

    - Step 2b: Enabling windows features on pro edition
        - In your search bar, search up 'Turn Windows features on or off'
        - From there, I want you to enable the features 'Hyper-V' 'Virtual Machine Platform' 'Windows Hypervisor Platform' 'Windows Subsystem for Linux'
        - Install features and restart once done
        
    - Step 3: Downloading Ubuntu (or any debian distro in that matter, personally I use mint as my wsl distro but for this guide, we'll use Ubuntu)
        - Go into powershell or cmd and run as admin, then run this command to install Ubuntu: wsl --install -d Ubuntu
        - Update your wsl in case it isn't already updated [here](https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package) and download the msi package and install it
        - Then set wsl to wsl2 (doing this step incase for some reason wsl version is 1): wsl --set-default-version 2
        - Go to search bar and open Terminal (if you don't have this app, please install it via Microsoft store, it's a great app for all terminals installed in your system) and open up a new tab of Ubuntu
        - Go through the setup process and boom, you have wsl running on your system

- Installing the necessary pkgs to run flowabot
    - 
    - Step 1: Install Git by running 'sudo apt update && sudo apt install git'
    - Step 2: Install software properties by running 'sudo apt update && sudo apt-get install curl software-properties-common'
    - Step 3: Install Node.js by running 'sudo apt update && curl -sL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt-get install nodejs'
    - Step 4: Install GCC by running 'sudo apt update && sudo apt install build-essential'
    - Step 5: Install Node-gyp by running 'sudo apt update && sudo npm install -g node-gyp'
    - Step 6: Install Dotnet
    - Step 7: Install Node Canvas by running 'sudo apt-get install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev && npm install canvas'

Create a discord bot
Create osu! API Key
Install .NET SDK
Install Node Canvas
Install PP repo
