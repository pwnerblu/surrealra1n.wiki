# Getting started:

Currently, to get surrealra1n on macOS, get the latest v1.3 beta or RC from releases.

Tested on macOS 15.6 and 26.2.

Unzip the release you have downloaded, and then open a terminal in the extracted release folder.

Set permissions for `surrealra1n.sh`.

`chmod +x surrealra1n.sh`

Afterwards, install xcode command line tools. 

`xcode-select --install`

Once that is complete, install Homebrew. Go to https://brew.sh for this part.

Once Homebrew is installed, install libimobiledevice, zenity, and Rosetta 2.

`brew install libimobiledevice`

`brew install libirecovery`

`brew install zenity` (not needed anymore)

`brew install binutils` (required for a future update when openra1n stuff is integrated)

`softwareupdate --install-rosetta` (only required on arm64 macOS, not on x86_64)

Once that is done, you should be able to run surrealra1n and let it fetch its binaries (make sure to update it if needed).

`./surrealra1n.sh` 

For tethered downgrading, you may go to the guides in this wiki.