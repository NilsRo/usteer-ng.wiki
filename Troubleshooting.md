Usteer does not solve infrastructural issues. It would be the best that there is only a small overlap between the APs so e.g. WiFi power should be optimized first. There are several guide out there. Without the station could possibly connect to an AP which is far away.

Also 802.11k/v/r should be enabled in every AP.

What is enabled by default:
* Roaming
* Dynamic Band Steering
* Transition request are enforced

What could be checked:
1. Start with Defaults. Config should be unchanged, adapt inter AP network only if LAN network is unsecure. The communication between APs is not encrypted and done via Multicasts.
2. Reduce roam_scan_snr if you like your stations stay longer on a bad AP. Be aware that they are roamed only to a better AP below -65 signal. If there is no AP available they stay untouched, so this is not a hard limit.
3. Station is moving from a very good 2,4Ghz signal to a worse 5Ghz signal without roaming/band steering
a. Activate probe steering. This will ignore probe requests on usteer-ng managed APs to lock the station to the AP connected to. (the AP is not visible for the station so there is no interuption) It can leave only if the target has a better rating.
b. Reduce aggressiveness for the station to 1 to avoid ping-pong between bands. This let the station decide where to roam. Transition requests are marked as a suggestion and not enforced.
4.  If band steering is involved set dynamic band steering interval to a higher value to wait longer for band steering request.