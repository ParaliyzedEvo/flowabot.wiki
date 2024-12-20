- Setting up wsl on your machine
    - 
    - Step 1: Going to BIOS
        - Check if your PC (specifically your motherboard and CPU) supports virtualization, if not, you may have to run Linux on a virtual machine and go to the [official guide](https://github.com/LeaPhant/flowabot?tab=readme-ov-file#Installation) on how to download flowabot on linux. But if your PC can run virtualization, we can move on to the next steps
        - Restart and go into bios and enable virtualization somewhere in your bios (can't tell you exactly where as people have different motherboards)

    - Step 2a: Enabling windows features on home edition via powershell (see step 2b if your running a pro edition of windows)
        - Go into powershell as admin and run this to enable wsl `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
        - Enable Virtual Machine Platform via `Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform`
        - Enable Hyper-V via `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`
        - Enable Windows Hypervisor Platform via `Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform`
        - Once done installing those features, restart pc

    - Step 2b: Enabling windows features on pro edition
        - In your search bar, search up 'Turn Windows features on or off'
        - From there, I want you to enable the features 'Hyper-V' 'Virtual Machine Platform' 'Windows Hypervisor Platform' 'Windows Subsystem for Linux'
        - Install features and restart once done
        
    - Step 3: Downloading Ubuntu (or any debian distro in that matter, personally I use mint as my wsl distro but for this guide, we'll use Ubuntu)
        - Go into powershell or cmd and run as admin, then run this command to install Ubuntu: `wsl --install -d Ubuntu`
        - Update your wsl in case it isn't already updated [here](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi) and download the msi package and install it
        - Then set wsl to wsl2 (doing this step incase for some reason wsl version is 1): `wsl --set-default-version 2`
        - Go to search bar and open Terminal (if you don't have this app, please install it via Microsoft store, it's a great app for all terminals installed in your system) and open up a new tab of Ubuntu
        - Go through the setup process and boom, you have wsl running on your system

- Installing the necessary pkgs to run flowabot
    - 
    - Step 1: Install Git by running `sudo apt update && sudo apt install git`
    - Step 2: Install software properties by running `sudo apt update && sudo apt-get install curl software-properties-common`
    - Step 3: Install Node.js by running `sudo apt update && curl -sL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt-get install nodejs`
    - Step 4: Install GCC by running `sudo apt update && sudo apt install build-essential`
    - Step 5: Install Node-gyp by running `sudo apt update && sudo npm install -g node-gyp`
    - Step 6: Install Dotnet
        - Step 6a: Download the sh script [here](https://dot.net/v1/dotnet-install.sh)
        - Step 6b: Open your wsl in the directory of where you put the dotnet-install file by typing wsl in the top of your explorer
        - Run the command `./dotnet-install.sh` and it should install dotnet 8.0
        - Check if you have installed it correctly by running `dotnet --info` and should show you the directories where the .NET SDKs are installed (specifically 8.0.404) and where the .NET Runtimes are installed (should be 8.0.11)
    - Step 7: Install Node Canvas by running `sudo apt-get install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev && npm install canvas`

- Create a discord bot
    - 
    - Step 1: Go to the [discord dev portal](https://discord.com/developers/applications)
    - Step 2: Log in and create an application 
    - Step 3: Set up the general information about the bot (profile, desc, name)
    - Step 4: Go to the tab where it says "OAuth2" and I want you to click the box where it says bot and it will pop out more options at the bottom
    - Step 5: Enable these options for the bot to work (note you can change this by making a role in your server and could configure the permissions there, but also modifying the permissions for the invite link can work also)
        - View Channels
        - Send Messages
        - Embed Links
        - Attach Files
        - Read Message History
        - Add Reactions
        - Use External Emojis
        - Use External Stickers
        - Use Embedded Activities
    - These are probably the basic permissions you need, but like I said, you can edit them to your liking
    - Step 6: Copy the generated URL and paste it into your browser and invite the bot you create into one of your servers that you have perms on (preferably one that you own)
    - Step 7: Go into the bot tab and add the banner, icon, and it's username (if you want)
    - Step 8: Under the section "Privileged Gateway Intents", I want you to enable all of the three options listed that are listed under

- Create osu! API Key and Client
    - 
    - Step 1: Log into your osu! account if you haven't already done so and go to settings
    - Step 2: I want you to scroll down and create a new Auth application by pressing the "New Auth Application" under own applications
    - Step 3: Create an application by just putting down the name of the application your creating
    - Step 4a: Get your osu! APIv1 key under the Legacy APIs section and it should show an application name called "osuplus", then just press show key and that's your API key
    - Step 4b: If it doesn't show up there, request a new key at https://osu.ppy.sh/p/api

- Install PP repo
    - 

- OPTIONAL
    - 
    - Getting Twitch commands to work (!uptime,!downtime,etc)
        - ada
    - Getting the Pexels key (haven't done personally)
        - Read the documentation [here](https://www.pexels.com/api/documentation/#authorization)
    - Getting the Last_fm key (haven't done personally)
        - Read the documentation [here](https://www.last.fm/api/authentication)
