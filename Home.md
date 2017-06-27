
<span id="top" class="anchor"></span> <span id="line-1" class="anchor"></span><span id="line-2" class="anchor"></span><span id="line-3" class="anchor"></span><span id="line-4" class="anchor"></span><span id="line-5" class="anchor"></span>
<table>
<colgroup>
<col width="100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p></p>
<div class="table-of-contents">
<p>Inhaltsverzeichnis</p>
<ol>
<li><a href="#Sigrok_Protocol_Decoder_GPIB">Sigrok Protocol Decoder GPIB</a>
<ol>
<li><a href="#Sigrok_Decoder_GPIB">Sigrok Decoder GPIB</a></li>
<li><a href="#GPIB_attributes">GPIB attributes</a></li>
<li><a href="#GPIB_State_Analysis">GPIB State Analysis</a></li>
<li><a href="#Links">Links</a></li>
</ol></li>
</ol>
</div></td>
</tr>
</tbody>
</table>

<span id="line-6" class="anchor"></span><span id="line-7" class="anchor"></span>

Sigrok Protocol Decoder GPIB
----------------------------

<span id="line-8" class="anchor"></span>
For GPIB (General Purpose Interface Bus, or HPIB, or IEEE488; 16 bits parallel) **protocol analysis** with a **Saleae Logic16** clone, I need a **Sigrok decoder**. It is <a href="http://sigrok.org/wiki/Protocol_decoders" class="http">planned</a>, but I like to use it now. So, I tried to program it myself. <span id="line-9" class="anchor"></span><span id="line-10" class="anchor"></span>

Not so easy, after the first look. The decoder <a href="http://sigrok.org/wiki/Protocol_decoder_HOWTO" class="http">HowTo</a> describes it on a high level, but misses a lot of details. So, I am trying to understand the **logic** at the <a href="http://sigrok.org/wiki/Protocol_decoder:ir_nec" class="http">example ir_nec</a>. <span id="line-11" class="anchor"></span><span id="line-12" class="anchor"></span>

After some reading I found decoder <a href="http://sigrok.org/wiki/Protocol_decoder:Parallel" class="http">parallel</a> most suited as a guide. <span id="line-13" class="anchor"></span><span id="line-14" class="anchor"></span>

On the right is a **picture** (click on the picture will expand it) of the GPIB connection. In order to make it easy, I used a 24 wire flat cable with a **GPIB-DB24** plug on one end, and a **26 pin** flat cable connector on the other side. A **26 pin pin-plug** with **wire-wrap pins** is used to have an easy connection to the **Saleae-Logic16 clone**. <span id="line-15" class="anchor"></span><span id="line-16" class="anchor"></span>

<img src="SigrokDecoderGPIB%20-%20rudiswiki9-Dateien/alert.png" title="/!\" alt="/!\" width="15" height="15" /> This project is also hosted on <a href="https://github.com/rudi48/sigrok-gpib" class="https">github - sigrok-gpib</a> <span id="line-17" class="anchor"></span><span id="line-18" class="anchor"></span>

<table>
<colgroup>
<col width="100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/SigrokDecoderGPIB?action=AttachFile&amp;do=view&amp;target=GPIB_saleae-logic16_DSC06596.jpg" class="attachment" title="{{attachment:GPIB_saleae-logic16_DSC06596.jpg||width=&quot;320&quot;}}"><img src="SigrokDecoderGPIB%20-%20rudiswiki9-Dateien/SigrokDecoderGPIB.jpg" title="attachment:GPIB_saleae-logic16_DSC06596.jpg" alt="attachment:GPIB_saleae-logic16_DSC06596.jpg" class="attachment" width="320" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-19" class="anchor"></span><span id="line-20" class="anchor"></span>

### Sigrok Decoder GPIB

<span id="line-21" class="anchor"></span>
I made a sample session file <a href="http://www.rudiswiki.de/wiki9/SigrokDecoderGPIB?action=AttachFile&amp;do=view&amp;target=hp1631ID.sr" class="attachment">hp1631ID.sr</a> with an **ID** poll of a HP logic analyzer HP1631D. Please see at <a href="http://www.rudiswiki.de/wiki9/GPIBtoUSB_Nano3#State_Analysis" class="http">State Analysis</a> for a GPIB decoding print. <span id="line-22" class="anchor"></span><span id="line-23" class="anchor"></span>

When you load the decoder **GPIB** in **Pulseview** the **channel ATN** must be set to **pin 14**, in order to decode the **GPIB commands**. **Channel EOI** is alread set to **pin 8**. <span id="line-24" class="anchor"></span><span id="line-25" class="anchor"></span>

It will easier the handling, to connect the **Logic Analyzer input bits** with the same **channel numbers** (0..15), as shown in the **protcol decoder**. <span id="line-26" class="anchor"></span><span id="line-27" class="anchor"></span>

The **source code** is named <a href="http://www.rudiswiki.de/wiki9/SigrokDecoderGPIB?action=AttachFile&amp;do=view&amp;target=__init__.py" class="attachment">__init__.py</a> and <a href="http://www.rudiswiki.de/wiki9/SigrokDecoderGPIB?action=AttachFile&amp;do=view&amp;target=pd.py" class="attachment">pd.py</a> and can be **viewed** via mouse click, and **downloaded**. <span id="line-28" class="anchor"></span><span id="line-29" class="anchor"></span>

The 2 files must be copied in, either: <span id="line-30" class="anchor"></span><span id="line-31" class="anchor"></span><span id="line-32" class="anchor"></span><span id="line-33" class="anchor"></span><span id="line-34" class="anchor"></span><span id="line-35" class="anchor"></span><span id="line-36" class="anchor"></span>

    # Ubuntu, user local
    $ mkdir ~/.local/share/libsigrokdecode/decoders/gpib
    or
    # Ubuntu, in sigrok installation
    $ sudo mkdir /usr/local/share/libsigrokdecode/decoders/gpib

<span id="line-37" class="anchor"></span><span id="line-38" class="anchor"></span>
<img src="SigrokDecoderGPIB%20-%20rudiswiki9-Dateien/alert.png" title="/!\" alt="/!\" width="15" height="15" /> Take care about the **2 underscores** of the **init** file. It can happen, that the operating system will modify them, as it happened to me on **Mac OS X**. Then the decoder gpib will **not load**, and you get no error message. <span id="line-39" class="anchor"></span><span id="line-40" class="anchor"></span>

For an **easier installation** (user local) you can also install via <a href="https://github.com/rudi48/sigrok-gpib" class="https">github</a>. <span id="line-41" class="anchor"></span><span id="line-42" class="anchor"></span>

The files must be placed in a new folder named **gpib**: <span id="line-43" class="anchor"></span><span id="line-44" class="anchor"></span><span id="line-45" class="anchor"></span><span id="line-46" class="anchor"></span><span id="line-47" class="anchor"></span><span id="line-48" class="anchor"></span><span id="line-49" class="anchor"></span><span id="line-50" class="anchor"></span><span id="line-51" class="anchor"></span><span id="line-52" class="anchor"></span><span id="line-53" class="anchor"></span><span id="line-54" class="anchor"></span><span id="line-55" class="anchor"></span><span id="line-56" class="anchor"></span><span id="line-57" class="anchor"></span><span id="line-58" class="anchor"></span><span id="line-59" class="anchor"></span><span id="line-60" class="anchor"></span><span id="line-61" class="anchor"></span><span id="line-62" class="anchor"></span><span id="line-63" class="anchor"></span><span id="line-64" class="anchor"></span><span id="line-65" class="anchor"></span><span id="line-66" class="anchor"></span><span id="line-67" class="anchor"></span><span id="line-68" class="anchor"></span><span id="line-69" class="anchor"></span><span id="line-70" class="anchor"></span><span id="line-71" class="anchor"></span><span id="line-72" class="anchor"></span><span id="line-73" class="anchor"></span><span id="line-74" class="anchor"></span><span id="line-75" class="anchor"></span><span id="line-76" class="anchor"></span><span id="line-77" class="anchor"></span><span id="line-78" class="anchor"></span><span id="line-79" class="anchor"></span><span id="line-80" class="anchor"></span><span id="line-81" class="anchor"></span><span id="line-82" class="anchor"></span><span id="line-83" class="anchor"></span><span id="line-84" class="anchor"></span><span id="line-85" class="anchor"></span><span id="line-86" class="anchor"></span><span id="line-87" class="anchor"></span><span id="line-88" class="anchor"></span><span id="line-89" class="anchor"></span><span id="line-90" class="anchor"></span><span id="line-91" class="anchor"></span><span id="line-92" class="anchor"></span>

    # path libsigrokdecode/decoders/gpib/

    # a quick test for a good installation, and showing the parameters is:
    $  sigrok-cli --protocol-decoders gpib --show
    ID: gpib
    Name: GPIB
    Long name: General Purpose Interface Bus
    Description: IEEE-488 GPIB / HPIB protocol.
    License: gplv2+
    Annotation classes:
    - items: Items
    - gpib: DAT/CMD
    - eoi: EOI
    Annotation rows:
    - bytes (Bytes): items
    - gpib (DAT/CMD): gpib
    - eoi (EOI): eoi
    Required channels:
    - d0 (D0): Data I/O bit 1, ch 0
    - d1 (D1): Data I/O bit 2, ch 1
    - d2 (D2): Data I/O bit 3, ch 2
    - d3 (D3): Data I/O bit 4, ch 3
    - d4 (D4): Data I/O bit 5, ch 4
    - d5 (D5): Data I/O bit 6, ch 5
    - d6 (D6): Data I/O bit 7, ch 6
    - d7 (D7): Data I/O bit 8, ch 7
    - eoi (EOI8): End or identify, ch 8
    - dav (DAV9): Data valid (clock), ch 9
    - nrfd (NRFD10): Not ready for data, ch 10
    - ndac (NDAC11): Not data accepted, ch 11
    - ifc (IFC12): Interface clear, ch 12
    - srq (SRQ13): Service request, ch 13
    - atn (ATN14): Attention, ch 14
    - ren (REN15): Remote enable, ch 15
    Optional channels:
    None.
    Options:
    - sample_total: Total number of samples (default 0)
    - state: state analysis ('False', 'True', default 'False')
    Documentation:
    This protocol decoder can decode the GPIB (IEEE-488) protocol.

    If the clock channel DAV is set, GPIB decoding is shown.

    If the total sample number is given, the last byte is shown.

    If option "state" is set "True", a GPIB "State Analysis" is printed
    in the terminal.

<span id="line-93" class="anchor"></span><span id="line-94" class="anchor"></span>
Below is a decoder **sample print** of the before mentioned **ID** poll. It is made with the command: <span id="line-95" class="anchor"></span><span id="line-96" class="anchor"></span><span id="line-97" class="anchor"></span>

    $ pulseview -i hp1631ID.sr 

<span id="line-98" class="anchor"></span><span id="line-99" class="anchor"></span>
The first picture shows in detail the **GPIB handshake**. <span id="line-100" class="anchor"></span>

<table>
<colgroup>
<col width="100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/SigrokDecoderGPIB?action=AttachFile&amp;do=view&amp;target=sigrok_decoder_gpib_handshake-940.png" class="attachment" title="{{attachment:sigrok_decoder_gpib_handshake-940.png||width=&quot;940&quot;}}"><img src="SigrokDecoderGPIB%20-%20rudiswiki9-Dateien/SigrokDecoderGPIB.png" title="attachment:sigrok_decoder_gpib_handshake-940.png" alt="attachment:sigrok_decoder_gpib_handshake-940.png" class="attachment" width="940" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-101" class="anchor"></span><span id="line-102" class="anchor"></span>
The second picture shows in detail the **last 4 bytes**, notice the **EOI signal** at the last data byte. <span id="line-103" class="anchor"></span>

<table>
<colgroup>
<col width="100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/SigrokDecoderGPIB?action=AttachFile&amp;do=view&amp;target=sigrok_decoder_gpib_end-940.png" class="attachment" title="{{attachment:sigrok_decoder_gpib_end-940.png||width=&quot;940&quot;}}"><img src="SigrokDecoderGPIB%20-%20rudiswiki9-Dateien/SigrokDecoderGPIB_002.png" title="attachment:sigrok_decoder_gpib_end-940.png" alt="attachment:sigrok_decoder_gpib_end-940.png" class="attachment" width="940" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-104" class="anchor"></span><span id="line-105" class="anchor"></span>
The third picture shows the whole GPIB session: command **ID**, answer **HP1631D**. <span id="line-106" class="anchor"></span>

<table>
<colgroup>
<col width="100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/SigrokDecoderGPIB?action=AttachFile&amp;do=view&amp;target=sigrok_decoder_GPIB_1088.png" class="attachment" title="{{attachment:sigrok_decoder_GPIB_1088.png||width=&quot;940&quot;}}"><img src="SigrokDecoderGPIB%20-%20rudiswiki9-Dateien/SigrokDecoderGPIB_004.png" title="attachment:sigrok_decoder_GPIB_1088.png" alt="attachment:sigrok_decoder_GPIB_1088.png" class="attachment" width="940" /></a></p></td>
</tr>
</tbody>
</table>

<span id="line-107" class="anchor"></span><span id="line-108" class="anchor"></span>
The GPIB rows contain the following data: <span id="line-109" class="anchor"></span>

<table>
<colgroup>
<col width="100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="http://www.rudiswiki.de/wiki9/SigrokDecoderGPIB?action=AttachFile&amp;do=view&amp;target=sigrok_decoder_GPIB_attributes-349.png" class="attachment" title="{{attachment:sigrok_decoder_GPIB_attributes-349.png||width=&quot;349&quot;}}"><img src="SigrokDecoderGPIB%20-%20rudiswiki9-Dateien/SigrokDecoderGPIB_003.png" title="attachment:sigrok_decoder_GPIB_attributes-349.png" alt="attachment:sigrok_decoder_GPIB_attributes-349.png" class="attachment" width="349" /></a></p></td>
</tr>
</tbody>
</table>

-   gpib:Bytes: the data bytes in **hexadecimal** format <span id="line-111" class="anchor"></span>

-   gpib:DAT/CMD: either data bytes in **ASCII** format, or decoded **commands** <span id="line-112" class="anchor"></span>

-   gpib:EOI: will show **EOI** if this signal accompanies the last data byte <span id="line-113" class="anchor"></span><span id="line-114" class="anchor"></span>

When you collect a **data stream** with **sigrok** (command line), or **pulseview** (sigrok with GUI), you have the possibility to save the data to a **session file** with the extension **xxx.sr**. In order to test **decoder software**, you can replay the collected data with the command line option **-i file-name**. <span id="line-115" class="anchor"></span><span id="line-116" class="anchor"></span><span id="line-117" class="anchor"></span>

### GPIB attributes

<span id="line-118" class="anchor"></span>
On the right you see a **picture** of the **gpib** decoder **attributes**, seen when you click on the flag **gpib** on the left in the **picture** above. <span id="line-119" class="anchor"></span><span id="line-120" class="anchor"></span>

The following is important: <span id="line-121" class="anchor"></span>

-   total number of samples: must be set, in order to decode the last byte. <span id="line-122" class="anchor"></span>
-   channel **ATN**: must be set to pin **14** <span id="line-123" class="anchor"></span>

-   channel **CLK**: must be set to pin **DAV** <span id="line-124" class="anchor"></span><span id="line-125" class="anchor"></span>

The **total number of bytes** 20000 was from the **capture session**: <span id="line-126" class="anchor"></span>

-   20 k samples at 500 KHz sample rate = 40 ms <span id="line-127" class="anchor"></span><span id="line-128" class="anchor"></span>

A short explanation for the GPIB command decoding, when line **ATN** was active: <span id="line-129" class="anchor"></span>

-   L4 = set device with GPIB address 4 to **Listener** <span id="line-130" class="anchor"></span>

-   T4 = set device with GPIB address 4 to **Talker** <span id="line-131" class="anchor"></span>

-   UNL = UNLISTEN <span id="line-132" class="anchor"></span>
-   UNT = UNTALK <span id="line-133" class="anchor"></span>
-   LF = LineFeed (end of line) <span id="line-134" class="anchor"></span>

-   EOI = End Or Identify <span id="line-135" class="anchor"></span><span id="line-136" class="anchor"></span>

### GPIB State Analysis

<span id="line-137" class="anchor"></span>
If you set in **attributes window** the **state analysis flag** to True, you will get in the terminal the following print, like a **State Analysis**: <span id="line-138" class="anchor"></span><span id="line-139" class="anchor"></span><span id="line-140" class="anchor"></span><span id="line-141" class="anchor"></span><span id="line-142" class="anchor"></span><span id="line-143" class="anchor"></span><span id="line-144" class="anchor"></span><span id="line-145" class="anchor"></span><span id="line-146" class="anchor"></span><span id="line-147" class="anchor"></span><span id="line-148" class="anchor"></span><span id="line-149" class="anchor"></span><span id="line-150" class="anchor"></span><span id="line-151" class="anchor"></span><span id="line-152" class="anchor"></span><span id="line-153" class="anchor"></span><span id="line-154" class="anchor"></span><span id="line-155" class="anchor"></span><span id="line-156" class="anchor"></span><span id="line-157" class="anchor"></span><span id="line-158" class="anchor"></span>

    GPIB State Analysis
         0; 3F;  63; UNL ;
         9; 5F;  95; UNT ;
        18; 24;  36; L4  ;
        25; 49;  73; I   ;
      4031; 44;  68; D   ;
      5843; 0A;  10; LF  ; EOI
      5852; 3F;  63; UNL ;
      5860; 5F;  95; UNT ;
      5869; 44;  68; T4  ;
     14830; 48;  72; H   ;
     15417; 50;  80; P   ;
     15536; 31;  49; 1   ;
     15656; 36;  54; 6   ;
     15775; 33;  51; 3   ;
     15895; 31;  49; 1   ;
     16106; 44;  68; D   ; EOI
     16123; 3F;  63; UNL ;
     16130; 5F;  95; UNT ;

<span id="line-159" class="anchor"></span>
The **data colums** are: <span id="line-160" class="anchor"></span>

-   sample number, in our case \* 2µs = \[µs\], total session length = 40,000 µs <span id="line-161" class="anchor"></span>
-   data byte in hexadecimal <span id="line-162" class="anchor"></span>
-   data byte in decimal <span id="line-163" class="anchor"></span>
-   ASCII or gpib decoding <span id="line-164" class="anchor"></span>
-   EOI flag <span id="line-165" class="anchor"></span><span id="line-166" class="anchor"></span>

The **logic** of the GPIB session is: <span id="line-167" class="anchor"></span>

-   Controller set the GPIB to UNLISTEN and UNTALK (neutral state) <span id="line-168" class="anchor"></span>
-   Controller set Device with GPIB address number 4 to LISTEN <span id="line-169" class="anchor"></span>
-   Controller send command 'ID LF+EOI' to Device with GPIB address number 4 (request Idendity string) <span id="line-170" class="anchor"></span>
-   Controller set the GPIB to UNLISTEN and UNTALK (neutral state) <span id="line-171" class="anchor"></span>
-   Controller set Device with GPIB address number 4 to TALK <span id="line-172" class="anchor"></span>
-   Device with GPIB address number 4 send the ID string 'HP1631D+EOI' to Controller <span id="line-173" class="anchor"></span>
-   Controller set the GPIB to UNLISTEN and UNTALK (neutral state) <span id="line-174" class="anchor"></span><span id="line-175" class="anchor"></span>

### Links

<span id="line-176" class="anchor"></span>
1.  <a href="http://www.eevblog.com/forum/testgear/ds1000z-series-serial-decode/msg644787/#msg644787" class="http">Convert Rigol DS1102E I2C CSV for Sigrok</a> <span id="line-177" class="anchor"></span>

2.  <a href="http://forum.hobbycomponents.com/viewtopic.php?f=6&amp;t=1411" class="http">Pulseview on windows 32/64 Bit with 8 Bit Logic Analyzer</a> <span id="line-178" class="anchor"></span>

3.  <a href="http://www.cnx-software.com/2015/09/27/using-usb123-usbee-ax-pro-5-usb-logic-analyzer-with-pulseview-in-linux/" class="http">USBee AX with Pulseview and decoder UART explained</a> <span id="line-179" class="anchor"></span>

4.  <a href="http://terminal28.blogspot.de/2016/07/getting-started-with-logic-analyzers.html" class="http">Pulseview with UART decoder and SPI and stacking nRF24L01</a> <span id="line-180" class="anchor"></span>

5.  <a href="http://sigrok6.rssing.com/browser.php?indx=9800496&amp;item=16" class="http">Sigrok Saleae Logic16 support</a> <span id="line-181" class="anchor"></span>

6.  <a href="http://sigrok6.rssing.com/chan-9800496/all_p1.html" class="http">Sigrok RSS feed, news</a> <span id="line-182" class="anchor"></span><span id="line-183" class="anchor"></span><span id="line-184" class="anchor"></span>



