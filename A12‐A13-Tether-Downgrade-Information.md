# Introduction

Last updated: 07/12/2026

So as of 06/18/2026, a bootROM exploit has released for A12/A13 devices (usbliter8 by Paradigm Shift). This requires additional hardware to exploit, such as a Waveshare RP2350 USB-A Mini

This exploit allows for stuff like tether downgrading vulnerable devices, assuming that latest SEP/baseband is compatible with the target iOS, and on iPhone 11 models, assuming that latest Rose firmware is also compatible with the target iOS.

# Supported Devices (in surrealra1n)

iPhone XR: iOS 14.0 - 15.6.1 (SEP is partially incompatible, device WILL be unable to activate)

iPhone XS: iOS 14.0 - 15.6.1 (SEP is partially incompatible, device WILL be unable to activate)

iPhone XS Max: iOS 14.0 - 15.6.1 (SEP is partially incompatible, device WILL be unable to activate)

iPad mini 5/iPad Air 3: iPadOS 14.0 - 15.6.1 (SEP is partially incompatible, device WILL be unable to activate)

iPhone SE 2nd generation: iOS 13.4.1 - 15.6.1, excluding iOS 14 (SEP is partially incompatible, device WILL be unable to activate)

iPhone 11: iOS 15.4 - 15.6.1 (SEP is partially incompatible, device WILL be unable to activate)

iPhone 11 Pro: iOS 15.4 - 15.6.1 (SEP is partially incompatible, device WILL be unable to activate)

iPhone 11 Pro Max: iOS 15.4 - 15.6.1 (SEP is partially incompatible, device WILL be unable to activate)

# SEP/baseband chart (A12 devices):

| Target iOS | Is it compatible? |
|----------|------:|
| 13.7 and below | No. Restore will fail |
| 14.0b1 - 14.0b4 | Yes, partially. Baseband should be compatible. |
| 14.0b5 - 15.6.1 | No, partially. Device will not activate. Baseband should be compatible. |

# SEP/baseband chart (A13 devices):

| Target iOS | Is it compatible? |
|----------|------:|
| 13.4 - 13.7 | Yes. But expect some things to break |
| 14.0b1 - 14.0b4 | Yes, partially. Baseband should be compatible. |
| 14.0b5 - 15.6.1 | No, partially. Device will not activate. Baseband should be compatible. |

# Rose compatibility chart (A13 Face ID devices):

| Target iOS | Is it compatible? |
|----------|------:|
| 15.3.1 and below | No. Restore might fail, device will not boot |
| 15.4 and above | Probably. Rose firmware from iOS 26 should work fine for iOS 15.4+ |

# Commonly asked questions

Q: What is the likeliness that other devices vulnerable to usbliter8 may be supported in the future?

A: No ETA. We have no idea when we will implement support for it.

Q: Will iOS 16 tethered downgrades be added?

A: We do not know. All we can say is that, it will be tricky, especially because Cryptex1 is a thing on iOS 16. Also, we would have to approach FUD validation patches differently or use latest signed AOP firmware among other things

Q: Can I set a passcode on the tethered downgrade?

A: No. If you do that, the device will SEP panic and reboot.

Q: Will the device get stuck in DFU mode after tether restoring?

A: Yes, but that is only the case on iOS 14 tethered. iOS 15 and later will just drop into recovery mode after.

# Conclusion

surrealra1n support for these devices are entirely experimental and should not be treated as a finished product yet.