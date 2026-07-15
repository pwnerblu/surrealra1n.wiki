Here's the list of known issues on some tethered downgrades with surrealra1n

# Tether downgrades on A11 devices

Setting a passcode will cause SEP panic skg/skgs. This is not going to be fixed, so don't set a passcode and don't set up Touch ID.

On 16.6.x, iMessage/SMS won't work. This is due to latest iOS 16 cryptex being partially incompatible with 16.6.x

On iOS 14.3-15.x, the device will be unable to activate (this is an issue on 16.x SEP), and potentially other things breaking

# Tether downgrade on A12/A13 device:

Setting a passcode will cause SEP panic skg/skgs. This is not going to be fixed, so don't set a passcode and don't set up Touch ID. Face ID will not work regardless

iOS 14.0-15.x will not activate (this is an issue on latest iOS 18.x/26.x SEP).

iPhone 11 Pro tether downgrade may fail at baseband update stage. See [this issue](https://github.com/pwnerblu/surrealra1n/issues/84) for more information. This may be fixed in the future.
UPDATE: There is a workaround, but it does break baseband 

# iPad Air 2/mini 4 12.0+ tether downgrades

Deep sleep issues. This is not going to be fixed (and any issues opened regarding deep sleep issues will be closed without response). 

Touch ID will not work on 13.7 and lower. USB accessories will not work on iOS 12.x

Though if you've tether downgraded to 14.8 or lower, jailbreak with the respective jailbreak for your version (for 12.x, use Chimera, for 13.x, use Odyssey, for 14.x, use Taurine), then add julioverne's repo (https://julioverne.github.io) and install Fiona from there. This can impact battery life though

# iPad Air 2/mini 4 11.3-11.4.1 tether downgrades

Electra/unc0ver won't work at all and there will be a kernel panic every single time you attempt to jailbreak it. To be fair, iOS 11 does not have any good jailbreaks at this time, but this can also be because a patched kernel is used.

Touch ID will not work. But everything else should work as normal

# iPad mini 4/iPhone 6 10.3.x tether downgrades

TotallyNotSpyware will not work because the kernel used on the tether downgrade is patched. MeridianFix may work though. Touch ID will not work either

# seprmvr64 downgrades

Touch ID will not work, Passcode will not work, and a lot of other things will not work. On cellular A8(X) devices, baseband will not work as well on the downgraded OS (you can always restore back to latest and your baseband will be fine). On A7 devices, baseband works fine.


