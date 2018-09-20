# Intro
This is mostly a scratch space at the moment in order to jot down notes about my build setup and the process for building Chromium and Oxidan.

## Prerequisites
I use [Solus](https://getsol.us/) to build Oxidan. The following is a great resource for setting up your build environment:  
[https://getsol.us/articles/software/building-android/en/](https://getsol.us/articles/software/building-android/en/)  
Then you should concentrate on the official Chromium build documentation here:  
https://chromium.googlesource.com/chromium/src/+/master/docs/android_build_instructions.md

## Get Stable Chromium
The Brave wiki is the best resource - these steps have been adapted from there:  
[https://github.com/brave/browser-android-tabs/wiki/Get-stable-chromium](https://github.com/brave/browser-android-tabs/wiki/Get-stable-chromium)

Scenario: The stable build is 60.0.3112.97. To find out the latest stable build, just visit omahaproxy.

1. Create chromium folder.
2. Go inside chromium folder.
3. Call fetch --nohooks android.
4. Go inside chromium/src folder.
5. Call git fetch origin 60.0.3112.97.
6. Call git checkout -b my_stable_branch FETCH_HEAD.
7. Call gclient sync --with_branch_heads.
9. Call gclient runhooks.
10. Call gn args out/Default.
11. Call ninja -C out/Default chrome_public_apk to make sure it is buildable.

## Get back to the "trunk"
Source https://www.chromium.org/developers/how-tos/get-the-code/working-with-release-branches

    # Make sure you are in 'src'.
    git checkout -f master
    gclient sync
    
## To be scripted
    # Set up environment
    CHROMIUM_PATH=/scratch/build/chromium/src
    OXIDAN_PATH=/scratch/build/oxidan
    DEPOT_TOOLS_PATH=$HOME/git/depot_tools   
    export PATH="$PATH:$DEPOT_TOOLS_PATH"

    # Update depot tools
    cd $DEPOT_TOOLS_PATH
    git pull
    # git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git  

    # Get stable Chromium https://github.com/brave/browser-android-tabs/wiki/Get-stable-chromium

    # Build tracking filter rules
    cd ${OXIDAN_PATH}/scripts
    ./create_blockfile.py

    cd $CHROMIUM_PATH

    # ***IMPORTANT: UPDATE VERSION NAME in GN_ARGS***

    GN_ARGS="$(sed 's~ *#.*$~~' $OXIDAN_PATH/scripts/GN_ARGS | grep -v ^$ | tr '\n' ' ')"

    # Build vanilla Chromium
    gn gen "--args=$GN_ARGS" out/chromium
    autoninja -C out/chromium chrome_modern_public_apk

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
    autoninja -C out/oxidan chrome_modern_public_apk

## Create a patch
    git add [files]
    git commit -m [commit message]
    git format-patch -o /tmp -1 [commitid]
