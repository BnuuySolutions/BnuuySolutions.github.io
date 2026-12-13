---
date: 2026-12-13
title: "SloppyACL (HoloLens 1 \"jailbreak\")"
description: "How a misconfigured ACL (weak permissions) on an Intel Media SDK library leads to privilege escalation on HoloLens 1."
author: meowybnuuy
---

# Preface
**__This writeup was not AI generated.__**

I am not a security researcher, there are people who are far better than me that are more knowledgeable than me on things such as exploiting bugs. All of this is "for fun" and purely learning experience for myself.

There is also currently no PoC available or anything released that uses this vulnerability, I just wanted to get this documented, as I feel that it should be extremely easy to implement. Sorry if anything is not what you expect.

# The story
Around October 2025, I bought a used (in slightly broken condition) HoloLens 1, I found it being such an interesting device, given that it has an Intel Atom (Cherry Trail) and runs a very lightweight version of Windows (based on Windows 10 Mobile, called Windows Holographic). I quickly realized there was not much you could do with this device anymore, the store barely worked, there was no apps or games, and the web browser is unusable.

Making matters worse, Microsoft *never* unlocked the device to tinkerers or tried giving people a path to run higher privilege apps on the HoloLens 1, meaning that you are essentially locked to UWP apps that may or may not work. The device was effectively e-waste, which I felt to be such a shame, as the waveguide displays in the HoloLens 1 are still pretty valuable and would be fun to tinker with, especially with all the sensors.

While the device is open to developers (you can make your own UWP apps for it easily, and deploy them easily), there isn't much outside of that. The HoloLens 1 stopped receiving feature updates in 2018, and stopped getting security updates in 2024, effectively making it e-waste.

# Going hunting
Around 6 months ago (June 2026), I started hunting for vulnerabilities for the HoloLens 1, I wanted to see if I could finally break it open.

To start with, I enabled developer mode on my HoloLens 1 and generated a pairing code. From there, with the help of [Ahmed Walid](https://x.com/AhmedWalid605), we figured out how to SFTP and SSH into the HoloLens 1, but quickly ran into a problem, there was no shell to use for SSH and running `cmd.exe` did nothing.

However, SFTP did work, and put us in a "development files" folder (`%FOLDERID_DevelopmentFiles%`), and then I found out that I was able to upload any executable to development files (due to a bug SFTP can only upload 32KB at a time and it disconnects you), such as `cmd.exe`, and that SSH would pretty much only run executables inside development files.

By uploading `cmd.exe` into development files, I could then run `ssh -oHostKeyAlgorithms=+ssh-rsa -oPubkeyAcceptedAlgorithms=+ssh-rsa -oCiphers=+aes128-cbc DevToolsUser@<local IP> "%FOLDERID_DevelopmentFiles%\\mycmd.exe"`, which brought me to a glorious command prompt running on my HoloLens 1.

I thought that I had jailbroken it, but in reality, I didn't get much further than this, I still couldn't touch the registry or make any changes to system files... So I gave up and felt defeated.

# Struck gold
And that brings us to last month (November 2026), I decided to try hunting again, this time, I was looking at the SFTP and SSH work that I did 6 months ago with a fresh mind. Using PowerShell on my HoloLens 1 (over SSH), I started looking at ACLs in random system files and folders, and I quickly noticed that one of the libraries inside the `Intel Media SDK` folder (because remember, the HoloLens 1 uses an Intel Atom) in `Program Files` had a pretty weak ACL (weak permissions), so I decided to try something.

I dumped the `mfx_mft_h264ve_32.dll` library from my HoloLens 1, and decided to try proxying it. Upon analysis, I saw that it was used by the `MixedRealityCapture.exe` process (which runs as `NT AUTHORITY/SYSTEM`) and that it was a COM library, which is a whole mess of spaghetti that I am not going to dive into and it is not important for this vulnerability, I just needed to proxy all of the functions that the original library exported.

I wrote a tiny proxy library that acted as a `mfx_mft_h264ve_32.dll` replacement and loaded the original which would be renamed, the proxy library would also write a log somewhere showing what the library is running under as (i.e. `NT AUTHORITY/SYSTEM`). I typed out a command into PowerShell on the HoloLens 1 to rename the original library, and it worked and I was shocked, then, I placed my proxy library into development files and then copied it over, and it didn't warn me about a lack of permissions.

Surely, Microsoft would have secured the HoloLens 1 against this kind of thing, right? Well, now that I have my proxy library copied over, I decided to reboot my headset to see if it would stick, and it did, and with that, I decided to try seeing if pressing the "capture display" button (and then stopping it) on my HoloLens 1 would trigger my proxy library.

I did that, and then checked to see if the log it was supposed to write actually existed, and it did... So I checked the contents and sure enough, I was now running my own code as `NT AUTHORITY/SYSTEM`, giving me privilege escalation. How could Microsoft misconfigure permissions in this way, in their own kernel/OS? I will never know, I guess.

# TL;DR;
By using DevToolsUser via SSH/SFTP on the HoloLens 1, you can replace `mfx_mft_h264ve_32.dll` (due to misconfigured/weak ACL) which is loaded by the `MixedRealityCapture.exe` process and run your own code on the HoloLens 1 as `NT AUTHORITY/SYSTEM`, which as far as I'm aware, is the highest level of privileges in NT.

# Thanks
- [Ahmed Walid](https://x.com/AhmedWalid605)
