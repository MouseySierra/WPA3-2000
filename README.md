# The WPA3-2000 Project
* WPA3-2000 is a project aiming to backport and unofficially implement WPA3 support into Windows 2000, XP, Vista, 7 and 8.x. It also includes Wi-Fi cards that support those versions of **Microsoft Windows**.
* *This project is a work in progress!*

![WPA3-2000 banner](https://raw.githubusercontent.com/MouseySierra/WPA3-2000/refs/heads/main/resources/github/banner.png)

## Introduction
This is a project that revolts around the Wi-Fi security standard WPA3. Since 2020, all modern Wi-Fi routers since now come with WPA3 and as such improves many security issues over WPA2. However, regardless of the new features and security enhancements, WPA3 has one issue:

*Windows versions below Windows 11 or Server 2022 <span style="color:red">_**DO NOT**_</span> have support for WPA3.*

This matters because if you use Windows 10 or Server 2019 and under, you can not connect or interact with networks on WPA3-Personal and WPA3-Enterprise at all. You'll just proceed to get either a network showing up, but is WEP and you proceed to get a "**Could not connect to this network**" error when attempting to authenticate, or the networks will not show up at all in the **Network and Sharing Center**.

## Roadmap
| Windows Version | Priority number  | Status  | WPA3-Transition Support Planned | WPA3-Enterprise Support Planned | WPA3-Personal Support Planned | Comment  |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Windows 2000  | 3  | Heldback  | ✔️ Yes  | ⚠️ Maybe  | ❌ Not considered  | Might begin with implementing enough for WPA3-Transition networks to work, but WPA3-Enterprise and WPA3-Personal will not be taken in mind until XP gets proper functionality.  |
| Windows XP  | 4  | Planned  |  ✔️ Yes  |  ⚠️ Maybe  | ⚠️ Maybe  | Following before 2000, will follow a similar procedure, although WPA3-Enterprise and WPA3-Personal would be more considered. Windows 2000 will get somewhat a fork of XP's implementation as per the same NT5 kernel.  |
| Windows Vista  | 1  | Planned  | ✔️ Yes   | ✔️ Yes  | ✔️ Yes  | Windows Vista will be the first to try and recieve WPA3 support, as per Longhorn it was the Windows version that changed the underground infrastructure of Windows NT.  |
| Windows 7  | 2  | Planned  | ✔️ Yes  | ✔️ Yes  | ⚠️ Maybe  | After Vista, 7 is the second priority. Might not do WPA3-Personal on 7, but will consider it as the time goes.  |
| Windows 8  | 6  | Unconsidered  | ⚠️ Maybe  | ❌ Not considered  | ❌ Not considered  | Microsoft began adding some new Wi-Fi features into Windows 8, such as Client Authentication Issuing certificates. Will follow same similar procedure as 2000.  |
| Windows 8.1  | 5  | Unconsidered  | ⚠️ Maybe  | ❌ Not considered  | ❌ Not considered  | Same reason as 8, but higher priority because more modern (6.3).  |

***Status Key:***

*Planned* = Eligible to recieve WPA3 from this project early on.

*Holdback* = Might be eligible or will recieve WPA3 a few subversions into the project.

**Unconsidered** = The OS kernel and/or functions are confusing/difficult to implement for, so support will be held back. 

# Frequently Asked Questions
## What is the main issue, then?
The main problem actually revolves around needing 2 guessable prerequisites in order to connect:

1. The operating system (in this case, >Windows 10/Server 2016) must support WPA3 via the Wi-Fi client.
2. The drivers for the network adapter must include the 802.11ax protocol to support WiFi 6, which is also technically, WPA3.

While the 1st can be done successfully (with pain), the 2nd option is where issues come into play. The 802.11ax protocol. As such, the driver itself (and also the Wi-Fi card) NEED to support this in order to authenticate.

## So how is this going to be achieved?
Considering the fact that drivers and the Wi-Fi card need to support 802.11ax to authenticate to WPA3 networks, it might seem like a brick wall. However, there are ways to get around this:

1. Using a modern Wi-Fi card with edited back-ported drivers for >Vista/7 support.
2. Implementing 802.11ax support into an older Wi-Fi card with Windows 2000+ support/drivers.

## Is Windows version support planned out?
Yes, I have made a table for every Windows version I plan to back-port WPA3 support to. You can find it at the top of this README.md.

## How are Wi-Fi cards and their drivers going to be managed with WPA3?
Honestly, I did not initially think of those when planning this project out. I had initially thought that it was only the Windows version that needed WPA3 support. However, since the Wi-Fi card also needs 802.11ax support, it's going to be a lot more tricky than expected.

This project may begin with modifying modern Wi-Fi card drivers, and attempting to backport support to the following in order:
* Windows Vista and above
* Windows XP (requires old school driver model)
* Windows 2000 (only as a can-you-do-it or is-it-possible challenge)

## WPA3-Transition on paper mentions it exists so that WPA2-only devices can connect to the WPA3 network. What's the issue?
This is actually where it gets interesting, and it explains why Windows 10 1607/Server 2016 are the minimum versions of Windows that can connect to a WPA3-Transition network. The reason is that the OS must support a wholeful of more stuff, such as CCMP, SAE and a ton more. The Wikipedia page on Wi-Fi Protected Access explains what WPA3 needs:

***"The new standard uses an equivalent 192-bit cryptographic strength in WPA3-Enterprise mode[18] (AES-256 in GCM mode with SHA-384 as HMAC), and still mandates the use of CCMP-128 (AES-128 in CCM mode) as the minimum encryption algorithm in WPA3-Personal mode. TKIP is not allowed in WPA3.***

***The WPA3 standard also replaces the pre-shared key (PSK) exchange with Simultaneous Authentication of Equals (SAE) exchange, a method originally introduced with IEEE 802.11s, resulting in a more secure initial key exchange in personal mode[19][20] and forward secrecy.[21] The Wi-Fi Alliance also says that WPA3 will mitigate security issues posed by weak passwords and simplify the process of setting up devices with no display interface.[2][22] WPA3 also supports Opportunistic Wireless Encryption (OWE) for open Wi-Fi networks that do not have passwords. The Wi-Fi Alliance calls OWE "Wi-Fi CERTIFIED Enhanced Open"; Wi-Fi manufacturers often refer to it as "Enhanced Open" rather than OWE.[23]"***

Since Windows 7 and under only support AES and TKIP, with Windows 8 and 8.1 only supporting a portion of CCMP, the connection is refused. Also, you might notice more protocols like 802.11s. Yep, more pain to go through!

## What inspired you to make this project? Why even bother?
My college recently migrated their Wi-Fi networks from WPA2-Enterprise to WPA3-Transition. While seemingly small to me at first, I got annoyed that Windows XP all the way to 10 1507 could not interact with the school network, and as such I had to go to 10 1607. I love Windows 8.1 and below, because they are more lightweight and more performant on my laptops, and modern Windows 10/11 has either driver issues, heat issues, or I just do not feel comfortable with the telemetry and speed coming from them. My school department also did not mind me on Windows XP and above, so this change to the network is what annoyed me.

## How long will this project take to even come into light? *
Right now I am only planning this project out and have no working release yet. I will need to research and discover (on my OWN, without ai) how Windows Wi-Fi support works, and then try to backport WPA3 through it.

It will take a long time, and I might need additional help. Speaking of..

## Will you need other people to help out?
Preferably yes, that would be helpful. As this is a convoluted topic to actually get going, more people would definitely be helpful to making the project actually be completed. 

I would like people who are professionals in **Windows DLLs**, Wi-Fi authentication, and people into RADIUS. Also, knowing **Assembly** and **C++** would be good down the road.

# Contributors
MouseySierra - Head Lead
