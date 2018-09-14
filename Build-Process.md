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

## To be scripted
    CHROMIUM_PATH=
    OXIDAN_PATH=
    cd $CHROMIUM_PATH/src

    GN_ARGS="$(sed 's~ *#.*$~~' $OXIDAN_PATH/scripts/GN_ARGS | grep -v ^$ | tr '\n' ' ')"
    gn gen "--args=$GN_ARGS" out/chromium
    ninja -C out/chromium chrome_modern_public_apk

    gn gen "--args=$GN_ARGS" out/oxidan
    ninja -C out/oxidan chrome_modern_public_apk

    sed -i -e 's/Chrome/Oxidan/g' chrome/android/java/strings/android_chrome_strings.grd

## Create a patch
    git add [files]
    git commit -m [commit message]
    git format-patch -o /tmp -1 [commitid]
