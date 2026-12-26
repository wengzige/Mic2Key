# Mic2Key setup guide

[简体中文](AGENTS.md) · **English**

Use the microphone button to start and stop dictation. Preserve existing keyboard shortcuts and leave Return unassigned. The commands below target the macOS setup tested here. For other devices, identify the actual button event first.

## 1. Check the shortcut and receiver

1. Open a blank document. Press the keyboard shortcut once, release it, speak, then press it again to stop. If no text appears, check the dictation settings first. In the tested Doubao setup, Right Option toggles dictation and holding Fn activates push-to-talk.
2. Run `hidutil list` to check the receiver name, vendor ID, and product ID. Ask the user to press the button three times, about two seconds apart. Briefly monitor only the target HID events. Verify the source, press and release events, and whether a single press triggers duplicates. Do not record ordinary keystrokes or audio.
3. Compare the events with the keyboard’s Volume Up key. Stop if the Mac receives only audio or can’t distinguish the two sources. Two identical receivers may both match the filter below. Identify the individual receiver before proceeding.

| Property | DJI Mic Mini 2 with USB-C mobile receiver |
| --- | --- |
| Device name | Wireless Mic Rx |
| VID / PID | `0x2CA3` / `0x4011` (decimal `11427` / `16401`) |
| Short press of the transmitter’s Link button | Consumer Volume Increment, `0xC000000E9` |
| Target key | Keyboard Right Alt (Right Option), `0x7000000E6` |

## 2. Remap only the receiver

Use one terminal session for the commands below. Define the device filter, read the current mappings, and save a copy of the result. Check whether another tool already remaps this key.

```bash
receiver='{"VendorID":11427,"ProductID":16401}'
hidutil property --matching "$receiver" --get UserKeyMapping
```

**Writing a mapping replaces the entire array.** Use the example below only after confirming that the filter matches the intended receiver, its mapping is empty, and Right Option toggles dictation. If other mappings exist, merge the entries and resolve any conflicts first. If the command returns no output, verify the device match before making any changes.

Before a trial, arrange for the original settings to be restored automatically after a timeout. Explain how to stop the trial manually. The following commands write and read back the mapping. They do not set a timer.

```bash
hidutil property --matching "$receiver" --set '{
  "UserKeyMapping":[
    {"HIDKeyboardModifierMappingSrc":0xC000000E9,
     "HIDKeyboardModifierMappingDst":0x7000000E6}
  ]
}'
hidutil property --matching "$receiver" --get UserKeyMapping
```

Verify the device, source key, and destination key in the output. Start and stop dictation five times with the microphone button. Then test the keyboard volume keys, Fn, Right Option, mouse clicks, and normal typing.

**To restore the original settings manually**, first stop any task added to reapply this mapping. Read the current mapping again. Run the commands below only if the original array was empty and the rule above is still the only entry. Otherwise, undo only your changes and preserve all other rules.

```bash
hidutil property --matching "$receiver" --set '{"UserKeyMapping":[]}'
hidutil property --matching "$receiver" --get UserKeyMapping
```

## 3. Troubleshoot by symptom

| Symptom | First check |
| --- | --- |
| The button does nothing | Try the keyboard shortcut. After reconnecting the receiver, verify the device match and read back the mapping. |
| The dictation window closes immediately | Check for push-to-talk mode, the wrong Option key, or duplicate events from one press. |
| The waveform moves but no text appears | Keep the microphone and phrase fixed. Try the keyboard shortcut. If both fail, ask the user to record and play back a non-sensitive phrase. Check the volume and both ends of the recording, then test the network separately. |
| Text appears in the preview but not in the document | Try a blank document in another editor. Check input focus, the active input method, and app permissions. |
| The first phrase fails after a period of inactivity | Note how long the device was idle and whether the second phrase works. Test reselecting the microphone and reconnecting to the network separately. |

### Only quick taps fail intermittently

A tap on Right Option averaged about 72 ms. The receiver’s button presses averaged less than 1 ms. These measurements cover the time from press to release, not the interval between taps.

Consider routing the button through an unused F18 shortcut and simulating a short Right Option press only if direct mapping is unreliable while the keyboard works consistently. The trial program sent eight simulated presses. That sample does not establish that longer presses improve recognition. Only add debouncing if you observe duplicate events.

The helper must stay running and may need additional permissions. Check that the shortcut is available and register it before changing the mapping. Release any keys the helper pressed if the trial is cancelled, an error occurs, or the device disconnects. Stop the helper and restore the previous settings immediately if mouse clicks or input focus behave unexpectedly.

<a id="network"></a>

### Cloud transcription and Clash Verge

In the tested setup, Doubao’s transcription improved for a time after the proxy was disabled. To check whether the proxy affects recognition, first confirm which microphone the input method uses. With the user’s permission, keep the microphone, shortcut, and phrase fixed. Test the original network route, then a direct connection, then the original route again. Run five trials per round and compare successful transcriptions and delays.

If a direct connection helps and the user agrees to use the local network connection for these requests, verify the process name with `ps -axo pid,comm | grep -i doubao`. In Clash Verge rule mode, prepend the following rule to the current subscription. Keep existing entries.

```yaml
prepend:
  - PROCESS-NAME,DoubaoIme,DIRECT
```

Start a new dictation session. In the Connections view, check the process, matched rule, and actual route. A DIRECT label alone does not confirm that this rule matched. To undo the change, remove only the rule you added.

## 4. Apply the mapping at login and on reconnect

Wait for the user to confirm the trial worked before setting up a per-user LaunchAgent. Use `RunAtLoad` for login and `LaunchEvents` with `com.apple.iokit.matching` for device arrival. Handle the XPC event, wait for the HID service to become available, and limit retries. Read back the mapping to verify it. A helper that only applies the direct mapping can then exit.

Test reconnecting the receiver and logging back in separately. Identify any untested cases. List the files added, permissions, background tasks, and uninstall commands. Remove temporary files created during the trial.

See [Apple key remapping](https://developer.apple.com/library/archive/technotes/tn2450/), [Apple XPC event handling](https://developer.apple.com/documentation/xpc/xpc_set_event_stream_handler%28_%3A_%3A_%3A%29), and [Clash Verge custom rules](https://www.clashverge.dev/guide/rules.html).
