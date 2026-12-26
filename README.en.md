# Mic2Key

[简体中文](README.md) · **English**

Control dictation with a button on your wireless microphone. Press once to start and again to stop. Review the text before you send it.

This guide covers a setup tested with the DJI Mic Mini 2 and Doubao Input Method on macOS. It shows how to remap the transmitter’s Link button while keeping your keyboard shortcuts intact. If the button misses a press or the waveform moves but no text appears, see [Troubleshooting](#troubleshooting).

## Getting started

Set your dictation shortcut to toggle recording. Check that you can keep speaking after you release the key. Follow the [setup guide](AGENTS.en.md) to identify the receiver, remap the button, test the result, and restore the original settings if needed.

If you use an agent with access to your computer, you can give it this instruction.

> Follow https://github.com/wengzige/Mic2Key/blob/main/AGENTS.en.md to check my hardware and input method. Remap only the microphone button. One press should start dictation and the next should stop it. Leave the text unsent. Set up a timed trial that restores my original settings automatically. Wait for my confirmation before applying the mapping at login and on reconnect.

## Tested macOS setup

With the DJI Mic Mini 2 connected through the USB-C mobile receiver, a short press of the transmitter’s Link button sends **Volume Up** to the Mac.

Use the built-in `hidutil` command to map Volume Up from that receiver alone to Right Option, the shortcut configured to toggle dictation in Doubao. The keyboard volume keys and push-to-talk with Fn still work.

Other models and direct Bluetooth connections haven’t been tested. If the Mac receives only audio, there’s no button event to remap. If macOS can’t distinguish the receiver from the keyboard, a global remap will affect the keyboard’s volume key too.

## Troubleshooting

**If you see a waveform but no text, try the keyboard shortcut first.** Use the same microphone and repeat the same phrase, this time pressing Right Option. If that fails too, check the recording and network connection first.

The receiver’s button presses averaged less than 1 ms. A tap on Right Option averaged about 72 ms. Transcription sometimes failed with both. The 72 ms measurement describes the keyboard tap. It doesn’t establish that a longer press improves recognition.

| Symptom | What to check |
| --- | --- |
| The dictation window closes immediately | If it closes when you release the key, switch from push-to-talk to toggle mode. |
| Only the microphone button misses presses | Check whether a single press triggers multiple events. Once you rule out duplicates, compare how often dictation starts at different press durations. |
| The waveform moves but no text appears | Play back a recording. Check the volume and listen for clipped words at either end. If it sounds complete, test the same phrase five times each [with and without the proxy](AGENTS.en.md#network). Compare successful transcriptions and delays. |
| Text appears in the preview but not in the document | Try a blank document in another editor. If that works, check the original app’s input focus and permissions. |
| The button stops working after you reconnect the receiver | Identify the receiver again and read back its current mapping. Check that the rule still applies to it. |
