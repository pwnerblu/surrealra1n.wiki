# Full guide:

This is how to downgrade untethered to a SEP compatible *or* compatible to untether downgrade to iOS version with surrealra1n.

**THIS REQUIRES VALID SHSH BLOBS FOR THE VERSION YOU'RE GOING TO! IF YOU DON'T HAVE VALID SHSH BLOBS, DO NOT PROCEED WITH THIS AND INSTEAD, FOLLOW [THE TETHERED DOWNGRADE GUIDE](https://github.com/pwnerblu/surrealra1n/wiki/Tethered-Downgrades-with-surrealra1n).**

SEP should also be compatible with target version before attempting.

First, open the terminal.

And then cd into the surrealra1n folder.

Make sure your device is connected.

Set permissions for surrealra1n if needed: `chmod +x surrealra1n.sh`

Then run:

`./surrealra1n.sh`

Select Downgrade Utilities in the menu options.

After that, select Restore (with SHSH Blobs).

Then select your target IPSW, and your target SHSH Blobs. 

Select Start Restore.

If it prompts you to enter DFU mode, follow the prompts.

Wait for everything to be prepared and for the device to restore to iOS with SHSH blob.

If everything is done correctly, your device should boot up!