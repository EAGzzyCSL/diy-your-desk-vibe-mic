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
| 1 desk clamp | [9.Solutions Python Double Clamp, 9.VP5081D](https://www.amazon.com/dp/B018494YE6) | Two rotating, side-opening jaws with a published range of 0–50 mm. One grips the desk edge (measure its full thickness, including any lip). The other closes around the 10 mm tube body and leaves the threaded end below it. [Manufacturer specifications and photos](https://us-9.solutions/python-double-clamp.html) |
| 1 hollow gooseneck | [PATIKIL 400 mm (15.7 in) gooseneck](https://www.amazon.com/dp/B0BCZ7JVND) | The tube has a 10 mm outer diameter and M10 threaded ends. The clamp grips the tube body. The original build used an unthreaded 8 mm tube with a bore of about 4 mm. Before ordering, confirm the narrowest bore, including at the threaded ends, is wider than the pigtail jacket. The listing omits that dimension. |
| 1 microphone head | [3.5 mm CTIA four-pole mini microphone](https://www.amazon.com/dp/B0HF538V12) | Choose the four-contact smartphone/headset version (three insulating bands on the plug). It needs a headset jack with microphone input. |
| 1 female socket with bare-ended cable | [3.5 mm four-pole female pigtail, 50 cm (1.6 ft)](https://www.amazon.com/dp/B0CYX17D9S) | The four 26 AWG wires feed down the tube. The nominal length difference is 10 cm (4 in). Dry-fit the bent arm and leave enough jacket below it to anchor the lead beside the terminal. Common 25–30 cm repair leads are too short. |
| 1 solderless male plug | [3.5 mm TRRS plug with four screw terminals](https://www.amazon.com/dp/B07V4W6RGY) | This plug takes 16–26 AWG wire, including the fine wires on the linked pigtail. The plug and terminal form a rigid unit listed at 43 × 23 mm. Allow room for it under the desk and run the extension to the computer. |
| 1 headset extension for under-desk routing | [KabelDirekt 6 ft (1.8 m) headset extension](https://www.amazon.com/dp/B00RXNUXGS) | The extension carries all four contacts, including the mic. Choose a length that reaches your computer from the clamp. For direct connection, check that the pigtail reaches without tension and the 23 mm-wide plug clears the port surround and adjacent plugs. |
| 1 small flat-blade screwdriver | [Wiha 2.5 mm slotted screwdriver](https://www.amazon.com/dp/B001ID8Z0U) | Use one you own if its tip fits the terminal screws. |

**If you reuse a clamp with a rod hole**, measure the smallest clear opening with the locking screw backed out. It must be wider than the widest part that will pass through, including any fixed collar or shoulder. Remove any detachable nut first and slide grommets into place afterwards. Then check that the screw reaches the narrower tube body and holds it with the bottom open for the cable. The author’s roughly 13 mm hole blocked a 13.2 mm tube, and some batches of the original clamp had screws too short to grip the 8 mm tube. [Original build notes](EXPERIENCE.md)

### Optional parts

- **USB input.** If your computer or dock lacks a headset input, use a [Movo USB-AC1 for USB-A](https://www.amazon.com/dp/B08BN4D9VZ) or a [CableCreation adapter for USB-C](https://www.amazon.com/dp/B075YFDJ4Q). On the linked USB-C model, the four-pole headset plug goes into the **black** jack. The pink jack takes a separate three-pole microphone.
- **Finishing the ends.** Two [10 mm inside-diameter silicone grommets](https://www.amazon.com/dp/B0F2H7YY7F) can tidy the ends of the linked 10 mm tube. The 15 mm figure on the listing is the panel cutout. The 10 mm center opening fits around the tube, but says nothing about retention of the socket. Secure the socket housing to the tube with tape or a tie and keep its mouth clear so the plug seats fully.

## Assembly

Before mounting anything, plug the mic straight into the intended headset jack or USB adapter, select the external input and record a phrase. Then add just the headset extension. Move the mic away from the computer and speak quietly close to it. These two recordings give you a baseline for testing the wired arm.

Check reach from your usual seat with a piece of string following the intended bend from the clamp to your mouth. Part of the 40 cm arm sits below the clamp, and bending it reduces the straight-line reach.

1. **Fit the clamp and tube first.** Attach one jaw to a flat section of the desk edge, up to 50 mm thick. Turn the other jaw so the arm can stand upright. Place the straight lower tube body into the open jaw from the side, keeping the thread, nut and cable outlet below it. Snug the jaw without flattening the hollow tube. Bend the arm to your working position and check that the tube neither slides nor rotates in the jaw.
2. **Feed the cable.** Straighten the arm and feed the bare wires from the top. The widest part of the cable jacket must slide through both end fittings and emerge below the clamp. The 26 AWG size describes a conductor inside the cable. For a pre-purchase fit check, ask for the jacket’s outside diameter and the tube’s smallest clear bore. If the cable catches, secure the extension socket at the top and run the extension along the outside, leaving slack at bends. You can then skip the terminal wiring. For internal routing, leave the female socket at the top and fit the screw-terminal plug only after the bare wires emerge.

   ![Original build showing the socket at the top and free wires at the bottom](images/cable-threading.png)

3. **Wire the plug with everything disconnected.** Match each socket contact to the same contact on the male plug. For a CTIA headset jack, the order from the tip of the plug to the cable is **tip = left, first ring = right, second ring = ground, sleeve = microphone**.

   The pigtail seller uses OMTP signal names and labels two wires “Pin 3” in the photo. To identify the wires, plug one end of a straight-through TRRS male-to-male cable into the socket. Use a continuity meter on the free plug to map its four contacts to the four wires. Map the screw terminals to their plug contacts the same way, then join tip to tip, each ring to its matching ring, and sleeve to sleeve. If you have no meter, the external extension route in step 2 uses the cable you tested above.

   Tighten each screw and gently tug each wire. With the mic and computer still disconnected, check that each contact conducts only to its matching contact at the other end.

4. **Test the microphone.** Plug the mic into the socket and the completed cable into the headset input or USB adapter, using the extension for reach. Select the external input in the system sound settings and in your dictation app. Speak softly into the mic from your usual sitting position and record a short phrase. Keep recording as you gently bend the arm into position. If audio drops out, check plug seating, terminal connections and cable slack before fastening the cable.
5. **Position it and secure the cable.** Adjust the tube until it holds the mic near your mouth without obstructing your screen. Check that both jaws hold their position with the mic installed. Secure the female socket at the top of the tube. Under the desk, anchor the cable on both sides of the terminal connection so the fine wires carry no load. Leave enough slack to bend the arm, then route the remaining cable to your computer.

   ![Cable jackets tied together to take tension off the screw terminals](images/cable-tie.png)

## Build notes and credits

EAGzzyCSL's [design notes (Chinese)](EXPERIENCE.md) explain why a finished 3.5 mm extension plug rarely fits through a thin gooseneck and describe other clamp and cable options. If you build one, the [build check-in](https://github.com/EAGzzyCSL/diy-your-desk-vibe-mic/issues/1) is a place to share a photo. For an Amazon build, the measured bore, cable diameter and microphone input used would help the next builder.

This English adaptation adds Amazon US alternatives to [EAGzzyCSL's original project](https://github.com/EAGzzyCSL/diy-your-desk-vibe-mic). The original documentation and author-owned illustrations are licensed under [CC BY 4.0](LICENSE). Third-party material belongs to its respective owners. The shopping links are unaffiliated. The author also recommends [Midscene](https://github.com/web-infra-dev/midscene), an open-source tool for operating devices with natural language.
