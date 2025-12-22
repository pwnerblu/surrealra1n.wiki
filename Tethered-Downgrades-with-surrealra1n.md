# Full guide:

This is how to downgrade tethered to a SEP compatible iOS version with surrealra1n.
If you're looking for downgrading to iOS 7.0-9.3.5 SEPless, follow the SEPless Tethered Downgrades with surrealra1n guide instead.

First, open the Linux terminal.

And then cd into the surrealra1n folder.

Make sure your device is connected.

Then run:

`./surrealra1n.sh --make-custom-ipsw [target iOS version IPSW] [latest iOS IPSW] [target iOS version, eg: 10.2.1]`

Make sure to write the iOS version correctly, as the method to make the restore chain + custom IPSW may vary on iOS versions below 11.3.

Wait for the custom IPSW to be made. It will also make a custom restore ramdisk with the patched ASR. 

Once the restore files are made, you can put your device into DFU mode.

WARNING: pwning an A7 device on Linux is hard, so if you don’t have access to a Mac or iOS device to use ipwnder, do not expect it to pwn on the first try.

Now restore to the target iOS version:

`./surrealra1n.sh --restore [target iOS version you made a custom IPSW for, eg: 10.2.1]`

Note: if you are restoring to iOS 10 tethered, make sure to have the iOS 10.3.3 IPSW because the iOS 10 SEP/Baseband has to be used instead. Additionally if you are using the latest surrealra1n beta and you are restoring to iOS 11.0 - 11.2.6, you will need iOS 10.3.3 IPSW for its SEP, because on iOS 11 versions below 11.3, the iOS 12 SEP is fully incompatible, but the iOS 10 SEP is partially compatible. And you will need to follow additional steps if restoring to iOS 11.0 - 11.2.6 (eg: booting an ssh ramdisk to back up activation tickets, etc)

After the device has successfully restored, it should now be in recovery mode. Note: for iOS 10 tethered restores, the recovery mode has a blank screen.

Now put the device into DFU mode and boot it:

`./surrealra1n.sh --boot [iOS version you have restored to, eg: 10.2.1]`

Now let it boot and set your device up as usual. You will need to redo the boot command if you shut off, restart, or let the battery die on your device.