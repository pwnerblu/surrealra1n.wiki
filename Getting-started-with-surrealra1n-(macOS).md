# Getting started:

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

`brew install binutils`

`softwareupdate --install-rosetta` (only required on arm64 macOS, not on x86_64)

Once that is done, you should be able to run surrealra1n and let it fetch its binaries (make sure to update it if needed).

`./surrealra1n.sh` 

For tethered downgrading, you may go to the guides in this wiki.