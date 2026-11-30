# HiBy R4 firmware 1.90 and Android Auto recovery

## Get the official firmware

On the standard HiBy R4, connect to Wi-Fi and open **Settings → System → System Updates → Check Version**. HiBy lists the standard R4 1.90 release under the November 26, 2026 entry. The R4 × Evangelion has a separate firmware entry. [HiBy firmware announcements](https://store.hiby.com/apps/help-center)

The tested migration used the official **Local update** option because the network check was unavailable. Use a package obtained from HiBy or its updater for your model and starting build. Our inspected incremental package required source build `eng.HiBy.20260807.114134` and targeted `eng.HiBy.20261111.122516`. Its SHA-256 was `a632ccba52eb2a60e960e6d696c93809926d9022518f174ed770fd64cd91df9e`. That hash identifies this particular package. Other official packages may differ.

## Upgrade from an existing rooted installation

1. Back up user data and preserve verified recovery images appropriate to your own unit. On our R4, returning directly to stock boot caused repeated Android startup failures because the updated Gearhead package was still classified as privileged after the Magisk allowlist disappeared.
2. In the successful recovery, we first restored the matching rooted boot image. Once rooted Android worked, we disabled Android Auto Enabler, rebooted into rooted Android, and confirmed that Package Manager no longer listed Gearhead and the overlay was absent. If Gearhead is still present or Android fails to boot, stop and consult the [recovery guide](RECOVERY.md) before proceeding.
3. Restore the verified stock boot image matching the installed firmware and verify stock Android starts. Run the official updater. On the tested Virtual A/B setup, the updater handled the abandoned transaction and wrote the target slot and shared super metadata. Let the updater manage snapshots.
4. After reboot, verify the target build, successful Android boot, and positive merge evidence. On our R4, the target boot logs showed `MergeCompleted` and successful cleanup. Verify storage and playback before rooting again.
5. If restoring root, follow the [rooting guide](ROOTING.md) using a pristine boot image verified against the installed 1.90 firmware. Re-enable Android Auto Enabler after checking the rooted boot. Use the [verification guide](VERIFY.md) to confirm the product stub and allowlist are mounted. An updated Gearhead should retain `SYSTEM`, `UPDATED_SYSTEM_APP`, `PRIVILEGED`, `PRODUCT`, and `MANAGE_USB`.

## Diagnose projection stopping after USB connects

On our R4, Google Play installed Android Auto 18.1.664444-release while the Magisk overlay and `MANAGE_USB` remained intact. USB accessory negotiation worked and projection began, then Gearhead reported `OutOfCarLifecycle`. Rolling back to 17.5.663214-release alone reproduced the failure. On 17.5, system logs showed audio recording denied and `Critical error 17: cannot capture audio` immediately before projection ended.

1. Confirm the package state and `MANAGE_USB` using the [verification guide](VERIFY.md). If Gearhead reaches projection but aborts with the audio capture error, check **Settings → Apps → Android Auto → Permissions → Microphone** and allow it.
2. The confirmed working configuration was 17.5.663214-release with Microphone, Phone (`READ_PHONE_STATE`), and Nearby devices (`BLUETOOTH_CONNECT` and `BLUETOOTH_SCAN`) allowed. Microphone and Phone changed before the same successful retest, so Phone's necessity remains unverified. Retest the same USB connection while parked.
3. If comparing versions, preserve the current signed APK set and verify the older bundle's package, signer, and device-compatible splits. Removing updates may reset Android Auto settings and runtime grants. Recheck them before testing.

Wired projection was restored and confirmed on firmware 1.90. Whether 18.1 works with the same runtime grants remains untested. After a future in-place update, recheck the grants and verify projection before calling the new version compatible.
