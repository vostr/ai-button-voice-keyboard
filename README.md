# Hardware AI Button Voice Keyboard

A keyboard with one button. Press it, say a sentence, and the text is typed into whatever field has focus.

**Stage: beta.**

![The working prototype on a breadboard](images/prototype.jpg)

## What it is

It is a keyboard. It has one button. It pairs over Bluetooth with any device that accepts a Bluetooth keyboard: a computer, a phone, a tablet, a TV box, a terminal in a workshop.

For the device it is plugged into, this is an ordinary HID keyboard and nothing else. There is no app to install, no driver, no account, no pairing wizard beyond the standard Bluetooth list.

## How it is used

1. Pair once: the device shows up in the Bluetooth list as a keyboard.
2. Put the cursor into any text field: a chat, a document, a search bar, an address line.
3. Press and hold the button, speak, release.
4. The sentence is typed into the field. A light on the device shows the state: listening, working, done.

## Why it exists

- **Dictation where usual dictation does not work.** A noisy workshop, a street, a meeting, a library, a train: bring the button to your mouth, press, speak or whisper, and the text appears where the cursor is. Nothing has to be opened, held or aimed.
- **A new standard for the input device.** Any device with Bluetooth and a text field becomes a device you can talk to: a phone, a laptop, a TV box, a terminal in a workshop. Pair once and it is a keyboard that types what you say. No app, no account, no vendor lock.

## The prototype

The first hardware prototype was assembled in about ten minutes from parts lying on the table: a small board, a microphone, a battery and one momentary button, all on a breadboard. It pairs as a keyboard and types the text.

![Prototype close-up](images/prototype.jpg)

Next: a dedicated board, a case and a battery that does not need a cable.

## What it is not

- Not a headset and not a microphone for calls: it produces text, not audio.
- Not an app: nothing is installed on the receiving device.
- Not tied to one platform: Windows, macOS, Linux, Android and anything else with Bluetooth HID.

## Stage

- Beta: the device is assembled, pairs as a keyboard and types the text; the board and the case are still the prototype's.
- The product is closed source; this repository describes the device.
- Questions and early access: [@vvvostr](https://t.me/vvvostr).
