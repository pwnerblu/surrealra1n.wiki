# Full guide:

This is how to downgrade tethered to iOS 7.0-9.3.5 without SEP via surrealra1n.

First, open the Linux terminal.

And then cd into the surrealra1n folder.

Make sure your device is connected.

Then run:

`./surrealra1n.sh --seprmvr64-ipsw [target iOS version IPSW] [latest iOS IPSW] [target iOS version, eg: 7.1.2]`

On v1.3 beta 12, run this for seprmvr64-ipsw:

`./surrealra1n.sh --seprmvr64-ipsw [8.4.x ipsw, specify any ipsw tho if you aren't doing an iOS 9 restore] [target iOS version IPSW] [latest iOS IPSW] [target iOS version, eg: 7.1.2]`

Make sure to write the iOS version correctly. iBSS and iBEC filenames are slightly different in iOS 7.0-7.1.2 compared to 8.0-9.3.5.

Wait for the custom IPSW to be made. If you chose to use iOS 8.4.x ramdisk option on iOS 9.0-9.3.5 restores (if the device came with iOS 8 or earlier originally), expect the process to take a little longer.

Once the restore files are made, you can put your device into DFU mode.

WARNING: pwning an A7 device on Linux is hard, so if you don’t have access to a Mac or iOS device to use ipwnder, do not expect it to pwn on the first try.

Now restore to the target iOS version:

`./surrealra1n.sh --seprmvr64-restore [target iOS version you made a custom IPSW for, eg: 7.1.2]`

~~WARNING (A8+ only): You might get an FDR error when trying to restore, especially if you started on iOS 10.3 or later. Solution: Go to iOS 10.2.1 first.~~ This has since been fixed by patching restored_external's FDR step always if you're restoring an A8+ device.

After the device has successfully restored, it should now be in recovery mode.

Now put the device into DFU mode and boot it:

`./surrealra1n.sh --seprmvr64-boot [iOS version you have restored to, eg: 7.1.2]`

On v1.3 beta 12, run this command instead for seprmvr64-boot:

`./surrealra1n.sh --seprmvr64-boot [iOS version you have restored to, eg: 7.1.2] [target iOS version IPSW]`

Now let it boot. You will need to redo the boot command if you shut off, restart, or let the battery die on your device.
You might not be able to activate after the restore, you can combat this by restoring activation tickets, or other methods which we will not get into detail on.