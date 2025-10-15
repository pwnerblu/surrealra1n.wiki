# Full guide:

This is how to downgrade tethered to a SEP compatible iOS version with surrealra1n.

First, open the Linux terminal.

And then cd into the surrealra1n folder.

Do not space the -, instead just type (hyphen: -) 2 times.

Then run:

sudo ./surrealra1n.sh - -make-custom-ipsw [target iOS version IPSW] [iOS 12.5.7 IPSW] [target iOS version, eg: 10.2.1]

Make sure to write the iOS version correctly, as the method to make the restore chain + custom IPSW may vary on iOS versions below 11.3.

Wait for the custom IPSW to be made. It will also make a custom restore ramdisk with the patched ASR. 

Once the restore files are made, you can put your device into DFU mode.

WARNING: pwning an A7 device on Linux is hard, so if you don’t have access to a Mac or iOS device to use ipwnder, do not expect it to pwn on the first try.

Now restore to the target iOS version:

./surrealra1n.sh - -restore [target iOS version you made a custom IPSW for, eg: 10.2.1]

After the device has successfully restored, it should now be in recovery mode. Note: for iOS 10 tethered restores, the recovery mode has a blank screen.

Now put the device into DFU mode and boot it:

./surrealra1n.sh - -boot [iOS version you have restored to, eg: 10.2.1]

Now let it boot and set your device up as usual. You will need to redo the boot command if you shut off, restart, or let the battery die on your device.