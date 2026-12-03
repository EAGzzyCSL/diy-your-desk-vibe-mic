# A desk-mounted microphone for voice coding

[简体中文](README.md) · English

Clamp a flexible arm to the edge of your desk and bring the microphone close enough to dictate quietly, even when you lean back. The cable runs inside the arm and under the desk. The mic head unplugs for replacement, and the build requires no soldering or drilling.

![The author's desk microphone positioned next to the chair](images/desk-photo.jpg)

A colleague photographed the author’s first build. [Original photo post](https://x.com/otto_ottomao/status/2125419882120687952)

A second builder tested the solderless version in the [original guide](README.md). The Amazon alternatives below were checked against their listings. This particular combination still needs a physical build test.

## Parts list

Links go directly to Amazon US. For other countries, use the model names and dimensions to find local equivalents. Quantities are for one microphone, even where the seller supplies a multipack.

| Part | Amazon US example | What to check |
| --- | --- | --- |
| 1 desk clamp | [EISCO multipurpose table clamp](https://www.amazon.com/dp/B07GC5WG23) | The jaws open to 65 mm (2.55 in). The separate rod holder takes rods up to 16 mm. Check that its screw grips the 10 mm tube and leaves the bottom clear for the cable. |
| 1 hollow gooseneck | [PATIKIL 400 mm (15.7 in) gooseneck](https://www.amazon.com/dp/B0BCZ7JVND) | The tube has a 10 mm outer diameter and M10 threaded ends. The clamp grips the tube body. The original build used an unthreaded 8 mm tube with a bore of about 4 mm. Before ordering, confirm the narrowest bore, including at the threaded ends, is wider than the pigtail jacket. The listing omits that dimension. |
| 1 microphone head | [3.5 mm CTIA four-pole mini microphone](https://www.amazon.com/dp/B0HF538V12) | Choose the four-contact smartphone/headset version (three insulating bands on the plug). It needs a headset jack with microphone input. |
| 1 female socket with bare-ended cable | [3.5 mm four-pole female pigtail, 50 cm (1.6 ft)](https://www.amazon.com/dp/B0CYX17D9S) | The four 26 AWG wires feed down the tube. This length leaves roughly 10 cm (4 in) below a 40 cm arm. Common 25–30 cm repair leads are too short. |
| 1 solderless male plug | [3.5 mm TRRS plug with four screw terminals](https://www.amazon.com/dp/B07V4W6RGY) | This plug takes 16–26 AWG wire, including the fine wires on the linked pigtail. The plug is built into the terminal block. |
| 1 headset extension for under-desk routing | [KabelDirekt 6 ft (1.8 m) headset extension](https://www.amazon.com/dp/B00RXNUXGS) | The extension carries all four contacts, including the mic. Choose a length that reaches your computer from the clamp. Skip it if your headset input is within reach of the short pigtail. |
| 1 small flat-blade screwdriver | [Wiha 2.5 mm slotted screwdriver](https://www.amazon.com/dp/B001ID8Z0U) | Use one you own if its tip fits the terminal screws. |

### Optional parts

- **USB input.** If your computer or dock lacks a headset input, use a [Movo USB-AC1 for USB-A](https://www.amazon.com/dp/B08BN4D9VZ) or a [CableCreation adapter for USB-C](https://www.amazon.com/dp/B075YFDJ4Q). On the linked USB-C model, the four-pole headset plug goes into the **black** jack. The pink jack takes a separate three-pole microphone.
- **Finishing the ends.** Two [10 mm inside-diameter silicone grommets](https://www.amazon.com/dp/B0F2H7YY7F) can tidy the ends of the linked 10 mm tube. Size these by the center opening. For the original 8 mm tube, use a 7–8 mm opening. Tape can hold the socket in place if you skip the grommets.

## Assembly

1. **Check the fit.** Measure the desk edge, including any lip underneath. Straighten the tube and try the bare end of the pigtail through it. The whole jacket should slide freely. If it catches, use the headset extension instead. Plug the mic straight into the headset extension, secure its socket at the top and tie the extension loosely along the outside. With this routing, skip the terminal wiring and go straight to the microphone test.
2. **Mount the tube and feed the cable.** If using grommets, slide them over the tube first. Fit the tube in the clamp's rod holder with the desk screw facing down. Leave the lower end exposed. Feed the bare wires in from the top, leaving the female socket at the microphone end. Attach the terminal block only after the wires emerge below the clamp.

   ![Original build showing the socket at the top and free wires at the bottom](images/cable-threading.png)

3. **Wire the plug with everything disconnected.** Match each socket contact to the same contact on the male plug. For a CTIA headset jack, the order from the tip of the plug to the cable is **tip = left, first ring = right, second ring = ground, sleeve = microphone**.

   The pigtail seller uses OMTP signal names, which swap ground and microphone. Match tip to tip, ring to corresponding ring, and sleeve to sleeve. Colors and terminal positions vary. If a diagram is ambiguous, insert an unplugged TRRS male-to-male cable into the socket and use a continuity meter on its exposed plug to identify each wire. You can check the male terminal block directly against its plug contacts.

   Tighten each screw, check that no strand touches the next terminal, and gently tug each wire.

4. **Test the microphone.** Plug the mic into the socket and the completed cable into the headset input or USB adapter, using the extension for reach. Select the external input in the system sound settings and in your dictation app. Speak softly into the mic from your usual sitting position and record a short phrase. If the input meter stays still, test the mic directly in the same port or adapter. If it works directly, check the extension and the four connections, especially ground and microphone.
5. **Position it and secure the cable.** Tighten the clamp onto the desk with the clamping screw underneath. Adjust the tube until it holds the mic near your mouth without obstructing your screen. Secure the female socket at the top of the tube. Under the desk, anchor the cable on both sides of the terminal connection so the fine wires carry no load. Leave enough slack to bend the arm, then route the remaining cable to your computer.

   ![Cable jackets tied together to take tension off the screw terminals](images/cable-tie.png)

## Build notes and credits

EAGzzyCSL's [design notes (Chinese)](EXPERIENCE.md) explain why a finished 3.5 mm extension plug rarely fits through a thin gooseneck and describe other clamp and cable options. If you build one, the [build check-in](https://github.com/EAGzzyCSL/diy-your-desk-vibe-mic/issues/1) is a place to share a photo. For an Amazon build, the measured bore, cable diameter and microphone input used would help the next builder.

This English adaptation adds Amazon US alternatives to [EAGzzyCSL's original project](https://github.com/EAGzzyCSL/diy-your-desk-vibe-mic). The original documentation and author-owned illustrations are licensed under [CC BY 4.0](LICENSE). Third-party material belongs to its respective owners. The shopping links are unaffiliated. The author also recommends [Midscene](https://github.com/web-infra-dev/midscene), an open-source tool for operating devices with natural language.
