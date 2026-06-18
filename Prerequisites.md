# **NOTE: You can now skip the first two steps by using the provided dockerfile and start.sh instead, just install an env file in root**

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

* ## Installing the necessary pkgs to run flowabot and flowabot itself

  * Step 1: Install Git and clone flowabot by running `cd && sudo apt update && sudo apt install git && git clone https://github.com/ParaliyzedEvo/flowabot.git && cd flowabot`
  * Step 2: Install software properties by running `sudo apt update && sudo apt install curl software-properties-common`
  * Step 3: Install NVM (Node Version Manager) by running `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash`
  * Step 4: Reload your shell by running `source ~/.bashrc`
  * Step 5: Install and use the Node.js version required by flowabot by running `nvm install && nvm use`

    * A: Verify that Node.js installed correctly by running `node -v`
    * B: Verify that npm installed correctly by running `npm -v`
  * Step 6: Install GCC and build tools by running `sudo apt update && sudo apt install build-essential`
  * Step 7: Install Dotnet

    * A: Download the sh script by doing `wget https://dot.net/v1/dotnet-install.sh`
    * B: Make the script executable by doing `chmod +x dotnet-install.sh`
    * C: Run the command `./dotnet-install.sh --channel 8.0`
    * D: Run `nano ~/.bashrc` and add this line at the bottom of the file: `export PATH="$HOME/.dotnet:$PATH"`
    * E: Reload the file by doing `source ~/.bashrc`
    * F: Check if you have installed it correctly by running `dotnet --info`
  * Step 8: Install Node Canvas dependencies by running `sudo apt install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev`
  * Step 9: Install OpenSSL development packages by running `sudo apt install libssl-dev`
    * A: Add the legacy repo: `echo "deb http://archive.debian.org/debian bullseye-security main" | sudo tee -a /etc/apt/sources.list`
    * A: Update and install: `sudo apt update && sudo apt install libssl1.1`
    * A: If you hit a GPG/signature error on that repo, you may need `sudo apt install --allow-unauthenticated libssl1.1` as a fallback
  * Step 10: Install flowabot dependencies by running `npm install`

    * A: If @napi-rs/canvas fails to install, make sure you completed Step 8 first without errors, then rerun npm install
  * Step 11: Verify that the correct Node.js version is being used by running `nvm current`

    * A: This should match the version specified in the repository's `.nvmrc` file (currently 26.3.0)

- Create a discord bot (Keep this tab open!!!)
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

- Create osu! API Key and Client (Keep this tab open!!!)
    - 
    - Step 1: Log into your osu! account if you haven't already done so and go to [settings](https://osu.ppy.sh/home/account/edit)
    - Step 2: I want you to scroll down and create a new Auth application by pressing the "New Auth Application" under [own applications](https://osu.ppy.sh/home/account/edit#OAuth)
    - Step 3: Create an application by just putting down the name of the application your creating
    - Step 4a: Get your osu! APIv1 key under the [Legacy APIs](https://osu.ppy.sh/home/account/edit#legacy-api) section and it should show an application name called "osuplus", then just press show key and that's your API key
    - Step 4b: If it doesn't show up there, request a new key at https://osu.ppy.sh/p/api 

- Install PP repo (for !pp command and other similar commands to work)
    -
    - Step 1: Run this command to download the osu-tools repo and build it: `cd && git clone --recurse-submodules https://github.com/ppy/osu-tools && cd osu-tools && dotnet build`

- Install both new and old oppai (difficulty and pp calculator) for oppai commands to work
    - 
    - Step 1: Downloading new oppai
        - A: Download the repo and unzip the repo by doing `wget https://github.com/Francesco149/oppai-ng/archive/HEAD.tar.gz && tar xf HEAD.tar.gz && rm HEAD.tar.gz`
        - B: Go into the repo and build it by doing `cd oppai-ng-* && ./build`
        - C: Move the oppai file into /usr/bin by doing `sudo install -Dm 755 oppai /usr/bin/oppai`
        - D: Check if it works by running `oppai`
        - E: Remove the repo by doing `cd && rm -rf oppai-ng-*`
    - Step 2: Downloading old oppai
        - A: Download the repo and build it by doing `git clone https://github.com/Francesco149/oppai.git && cd oppai && ./build.sh`
        - B: Rename the oppai file to oppaiold by doing `mv oppai oppaiold`
        - C: Move the oppaiold file into /usr/bin by doing `sudo install -Dm 755 oppaiold /usr/bin/oppaiold`
        - D: Check if it works by doing `oppaiold`
        - E: Remove the repo by doing `cd && rm -rf oppai`

- OPTIONAL
    - 
    - Getting Twitch commands to work (!uptime,!downtime,etc)
        - Step 1: Go to the [Twitch Dev Console](https://dev.twitch.tv/console) and go to the applications tab
        - Step 2: Go register a new application and for the application name, put whatever. For the OAuth Redirect, put `https://twitchtokengenerator.com` and create it
        - Step 3: Press manage on your new application and create a new secret id at the bottom of the page
        - Step 4: Go to the [Twitch Token Generator](https://twitchtokengenerator.com)
        - Step 5: Put in your Client ID and Client Secret into the first two boxes you see
        - Step 6: Go to the 'Available Token Scopes' section and enable these scopes:
            - user:read:email
            - analytics:read:games
            - chat:read
            - channel:read:stream_key
        - Step 7: At the bottom of the scope options, press generate token and it should prompt you to authorize your application you created
        - Step 8: Authorize your application and it should redirect you to the generator website where I want you to **Keep this tab open!!!**
    - Installing ffmpeg (for better and faster renders) **Keep this tab open!!!**
        - Install ffmpeg by running: `sudo apt update && sudo apt install ffmpeg`
        - Find where ffmpeg is installed by running: `which ffmpeg` 
    - Getting the Pexels API key (haven't done personally)
        - Read the documentation [here](https://www.pexels.com/api/documentation/#authorization)
    - Getting the Last_fm API key (haven't done personally)
        - Step 1: Go to https://www.last.fm/api/account/create and log in
        - Step 2: Enter your application name and either put dummy urls or leave them blank (along with description)
        - Step 3: Get api key and copy it
