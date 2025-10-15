# Full guide:

This is how to OTA downgrade your iPhone 5s to iOS 10.3.3 with surrealra1n. If you have an A7 device but it isn’t an iPhone 5s, you must use Legacy iOS Kit instead to OTA downgrade as surrealra1n currently does not support downgrading any other devices than the iPhone 5s. If you do not want to use surrealra1n to OTA downgrade to iOS 10.3.3, you can use Legacy iOS Kit instead (btw you MUST use legacy iOS kit instead if you have a Mac and you don’t have a Linux computer): https://github.com/LukeZGD/Legacy-iOS-Kit

Do not space the -, instead type (hyphen 2 times when you need to: -).

To OTA downgrade, first put your device into DFU mode. Then run:

./surrealra1n.sh - -ota-downgrade [iOS 10.3.3 ipsw file]

NOTE: pwning an A7 device on Linux is hard, so if you have a Mac or spare iOS device, proceed to pwn with ipwnder instead.

After your device has entered pwndfu mode, wait for the device to restore to iOS 10.3.3, then after it has completed, your device should boot to the Hello screen. After that, set up your device as usual.