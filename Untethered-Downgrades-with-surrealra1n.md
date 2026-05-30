# Full guide:

This is how to downgrade untethered to a SEP compatible iOS version with surrealra1n.

**THIS REQUIRES VALID SHSH BLOBS FOR THE VERSION YOU'RE GOING TO! IF YOU DON'T HAVE VALID SHSH BLOBS, DO NOT PROCEED WITH THIS AND INSTEAD, FOLLOW [THE TETHERED DOWNGRADE GUIDE](https://github.com/pwnerblu/surrealra1n/wiki/Tethered-Downgrades-with-surrealra1n).**

First, open the terminal.

And then cd into the surrealra1n folder.

Make sure your device is connected.

Then run:

`./surrealra1n.sh --downgrade [target iOS version IPSW] [your SHSH blobs]`

When it asks to input your iOS version: `What is the iOS version you are downgrading to:`, input the exact version number you're trying to downgrade to, then press enter.

Remember to put your device INTO DFU MODE when you do this!

If the restore completes successfully, it should boot to the Setup screen normally