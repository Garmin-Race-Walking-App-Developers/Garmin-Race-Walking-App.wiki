# Developer's Getting Started Guide

*   [Environment Set-up](#environment-set-up)
    *   [Set up the project in Visual Studio Code](#set-up-the-project-in-visual-studio-code)
    *   [Download and install the Garmin Connect IQ SDK](#download-and-install-the-garmin-connect-iq-sdk)
    *   [Setup the simulator](#setup-the-simulator)
        *   [Flash the board](#flash-the-board)
        *   [Add USB COM-port to simulator](#add-usb-com-port-to-simulator)
*   [Making Changes](#making-changes)
    *   [Before making changes](#before-making-changes)
    *   [When ready to push changes](#when-ready-to-push-changes)
    *   [When ready to merge](#when-ready-to-merge)
    *   [Testing Changes](#testing-changes)
*   [Troubleshooting](#troubleshooting)

# Environment Set-up

## Set up the project in [Visual Studio Code](https://code.visualstudio.com/)

*   [Clone](https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html#clone-a-repository)
     the [repository](#)
    
*   Open The workspace
    
    *   File -> Open Workspace from File … -> open “garmin-race-walking-app.code-workspace”
        
*   Install workspace recommended extensions
    

## Download and install the [Garmin Connect IQ SDK](https://developer.garmin.com/connect-iq/overview/)

*   Set the SDK version to 6.3.1
    
*   Run the Monkey C: Verify Installation command to ensure the development environment is correctly setup
    
    *   Command short-cut on windows: control+shift+p
        
    *   Command short-cut on windows: command+shift+p
        

## Setup the simulator

*   Required hardware: [Nordic NRF52-DK](https://www.nordicsemi.com/Products/Development-hardware/nrf52-dk)
    
*   Detailed guide: [Getting Started with Connect IQ BLE Development](https://developer.garmin.com/connect-iq/core-topics/bluetooth-low-energy/)
    

#### Flash the board

*   Detailed guide: [A Detailed Guide](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/device_guides/working_with_nrf/nrf52/gs.html)
    
*   Download and Install [nRF Connect for Desktop](https://www.nordicsemi.com/Products/Development-tools/nrf-connect-for-desktop)
    
*   If using macOS, developers will need to manually install the [JLink/JTrace USB drivers](https://www.segger.com/downloads/jlink/JLink_MacOSX_V622g.pkg)
    
*   From nRF Connect Software:
    
    *   Install the “Programmer” tool, then open it
        
    *   In the Programmer tool click “SELECT DEVICE”
        
    *   Select your nRF52-DK
        
    *   Add the [Garmin nRF52 DK Firmware](https://developer.garmin.com/connect-iq/core-topics/bluetooth-low-energy/)
         into the programmer
        
    *   Select “Erase & write”, if done correctly the File memory layout graphs will look identical
        

#### Add USB COM-port to simulator

*   Start the simulator:
    
    *   Select “Run App” from the “Run and Debug” menu in Visual Studio Code
        
*   From the simulator:
    
    *   Select Settings -> BLE Settings
        
    *   Set the open COM port that the NRF52-DK is using
        
    *   Tips on finding the port: [here](#)
        
    *   If on MacOS you may need to: File->Reset Simulator
        

# Making Changes

*   dev is the default plan, all feature branches should be created from dev.
    
*   Development process:
    
    *   Request to merge feature branch into dev branch
        
    *   Maintainers merge dev branch into stg branch for testing
        
    *   Merge stg branch into main branch for deploying
        

#### Before making changes

*   Pull first to make sure dev is up to date! `git pull`
    
*   From dev: Create new branch `git checkout -b <new-branch-name>`
    

#### When ready to push changes

*   Commit changes `git commit -m "<commit name>"`
    
*   Push changes as a new upstream branch
    
    *   `git push --set-upstream origin/<branch-name>`
        
    *   git gives you this command to copy paste if you `git push`
        

#### When ready to merge

*   create a Merge Request in gitlab
    
    *   Include information about the changes and a video or screen shot of it working
        

#### Testing Changes

*   Launch app in simulator
    
    *   Run app from launch options
        
*   Running on the watch
  
    *   Build image: `CMD/CTRL + Shift + P` -> `MonkeyC: Build for Device`
        
        *   select the './RwecsConnect/bin\` dir as the build directory
            
        *   Select debug version to capture detailed logs and stack trace
            
        *   Add the .prg and debug.xml to the watches app folder
            

# Troubleshooting

*   All troubleshooting articles are under this directory: [VSCode Troubleshooting (Work In Progress)](https://rewcsgarmin.atlassian.net/wiki/spaces/GRWA/pages/458753)
    
*   Feel free to write up or request new articles if you cannot find your problems listed here.