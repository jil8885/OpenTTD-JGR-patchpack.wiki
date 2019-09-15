Build Environment
- OS based on Ubuntu 18.04 or later

Setup dependancies
- Download and extract android sdk and ndk file, and add where you extract to path
- Enter this command to install necessary packages

`sudo apt install build-essential pkg-config libsdl1.2-dev git zlib1g-dev liblzo2-dev liblzma-dev libfontconfig-dev libicu-dev libfluidsynth-dev openjdk-8-jdk ant`

Building
- `git clone https://github.com/jil8885/commandergenius && cd commandergenius`
- `git submodule update --init --recursive --force`project/jni/application/openttd-jgrpp/src
- `keytool -genkey -v -keystore ~/.android/debug.keystore -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 36500`
- `./changeAppsetting.sh -a`
- `./build.sh` 

