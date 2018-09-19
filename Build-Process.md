# Intro
This is mostly a scratch space at the moment in order to jot down notes about my build setup and the process for building Chromium and Oxidan.

## Prerequisites
I use [Solus](https://getsol.us/) to build Oxidan. The following is a great resource for setting up your build environment:  
[https://getsol.us/articles/software/building-android/en/](https://getsol.us/articles/software/building-android/en/)  
Then you should concentrate on the official Chromium build documentation here:  
https://chromium.googlesource.com/chromium/src/+/master/docs/android_build_instructions.md

## Get Stable Chromium
The Brave wiki is the best resource:  
[https://github.com/brave/browser-android-tabs/wiki/Get-stable-chromium](https://github.com/brave/browser-android-tabs/wiki/Get-stable-chromium)
    
    RETVAL 0
    gclient sync --with_branch_heads
    


## To be scripted
    CHROMIUM_PATH=/scratch/build/chromium/src
    OXIDAN_PATH=/scratch/build/oxidan
    DEPOT_TOOLS_PATH=$HOME/git/depot_tools
    
    export PATH="$PATH:$DEPOT_TOOLS_PATH"
    cd DEPOT_TOOLS_PATH
    git pull
    # git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git  

    # Get stable Chromium https://github.com/brave/browser-android-tabs/wiki/Get-stable-chromium 
    # Update the path to use the bundled depot_tools to ensure version compatibility before the build
    source ~/.bashrc
    export PATH="$PATH:$CHROMIUM_PATH/third_party/depot_tools"

    # Build tracking filter rules
    cd ${OXIDAN_PATH}/scripts
    ./create_blockfile.py

    cd $CHROMIUM_PATH

    # IMPORTANT: UPDATE VERSION NAME in GN_ARGS

    GN_ARGS="$(sed 's~ *#.*$~~' $OXIDAN_PATH/scripts/GN_ARGS | grep -v ^$ | tr '\n' ' ')"

    #

    # Build vanilla Chromium
    gn gen "--args=$GN_ARGS" out/chromium
    ninja -C out/chromium chrome_modern_public_apk

    # Apply patches
    git am ${OXIDAN_PATH}/patches/*.patch

    # Copy over tracking code
    cp ${OXIDAN_PATH}/scripts/tpfilter_entries.h net/url_request/
    cp ${OXIDAN_PATH}/code/tpfilter* net/url_request/

    # Final Rebrand
    sed -i -e 's/Chrome/Oxidan/g' chrome/android/java/strings/android_chrome_strings.grd
    rsync -a "${OXIDAN_PATH}/res/" chrome/android/java/res_chromium/

    # Build Oxidan
    gn gen "--args=$GN_ARGS" out/oxidan
    ninja -C out/oxidan chrome_modern_public_apk

## Create a patch
    git add [files]
    git commit -m [commit message]
    git format-patch -o /tmp -1 [commitid]
