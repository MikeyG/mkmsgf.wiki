## General
I used the MKMSGF from the 4.5 toolkit which has the following header:  
~~~~
Operating System/2 Make Message File Utility (MKMSGF)
Version 4.00.007 Oct  4 2001
Copyright (C) IBM Corporation 1987, 1990, 1993-2001
Copyright (C) Microsoft Corp. 1987, 1990
All rights reserved.
~~~~
## End of Line
During decompile testing, I would decompile a known MSG file and, once that was finally working to my satisfaction, compile with the original MKMSGF. This would result in the following error:  
  
`MKMSGF: Invalid message file format`  
  
The actual steps:  
- Use an old MSG text file and compile with the above IBM MKMSGF.
- Use MKMSGD and decompile the MSG file which succeeded.
- Attempt to compile the new MSG text file with the IBM MKMSGF
- Resulted in an Invalid message file format error
  
Looking at the files with a hex edit program, I found the difference to be that the decompile header and identifier were both written with just a carriage return \<CR> while the message files ended with a linefeed \<LF> and \<CR>, in hex 0x0D 0x0A.  
  
Here is what I would call somewhat of a quirk with the ArcaOS e.exe (AE v1.9.8) if the lines at the start of the file end only with \<CR> they will be invisible. If lines later in the file end in \<LF> \<CR>, a small square will be displayed before the \<CR>.  
  
Anyway, the problem was that I wrote out the identifier during the info header write using a "\\n" which results in the identifier ending being 0xOA. The IBM MKMSGF reads the input file and discards comments without regard to the line ending. However, every line starting with the identifier must end with 0x0D 0x0A. I moved the identifier write to the readmessages( ) function and fixed it. 
    
I can conclude that the old MKMSGF needs the \<LF> \<CR> at the end of each line. What I have not looked into is if `DosGetMessage( )` also needs the message to end in \<LF> \<CR>.  

## Header Issues  
Not really an issue with the compiler, but the construction of the MSG file. I tested several files and all the version 2 compiled MSG files decompiled as expected. However, older MSG files were difficult. Some of the header information is missing. Here is the header structure for a version 2 MSG:
~~~~
// Header of message file
typedef struct _MSGHEADER
{
    uint8_t magic_sig[8];  // Magic word signature
    uint8_t identifier[3]; // Identifier (SYS, DOS, NET, etc.)
    uint16_t numbermsg;    // Number of messages
    uint16_t firstmsg;     // Number of the first message
    int8_t offset16bit;    // Index table index uint16 == 1 or uint32 == 0
    uint16_t version;      // File version 2 - New Version 0 - Old Version
    uint16_t hdroffset;    // pointer - Offset of index table - size of _MSGHEADER
    uint16_t countryinfo;  // pointer - Offset of country info block (cp)
    uint32_t extenblock;   // pointer to ext block - 0 if none
    uint8_t reserved[5];   // Must be 0 (zero)
} MSGHEADER, *PMSGHEADER;
~~~~


The following is from la1.msg file that randomly chose:
~~~~
FF 4D 4B 4D 53 47 46 00 4C 41 31 51 00 01 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
~~~~
Now to break this down:
~~~~
FF 4D 4B 4D 53 47 46 00 - signature for MKMSGF
4C 41 31                - identifier
51 00                   - 0051 (81) Number of messages
01 00                   - 0001 (01) Number of the first message
01                      -   01 (01) Index table index uint16 == 1 or uint32 == 0
00 00                   - 0000 (00) Version (older files seem too always be 0

The remainer:

00 00 00 00 00 00 00 00 00 00 00 00 00
~~~~
I ran into trouble with these files because hdroffset is 0x0000 rather than the expected 0x001F which is the header size. Additionally, countryinfo and extenblock do not exist in pre-version 2 files. This in turn means FILECOUNTRYINFO is not used so to find the message offset use: numbermsg * offset16bit result, determines 2 or 4 size.  

## Garbage at End of File  
At the end of some MSG is unused "stuff". This is an example using the brz.msg file:
~~~~
BRZ0042I: 
BRZ0043E: Hardware Fault: an adapter check occured.
BRZ0044E: No memory available for this configuration. Check PROTOCOL.INI parameters.
BRZ0045E: The offending frame is: %1
%0
~~~~
The above is the decompile result. Initially, you might think that last line is a MKMSGD bug, but it is not. This is the end hex dump:
~~~~
43 4F 4C 2E 49 4E 49 20 70 61 72 61 6D 65 74 65 72 
73 2E 0D 0A 45 54 68 65 20 6F 66 66 65 6E 64 69 6E 
67 20 66 72 61 6D 65 20 69 73 3A 20 25 31 0D 0A 1A
~~~~
See the 0x1A final byte? Yeah, that should not be there; however, it decompiles correctly:
~~~~
; ********** MKMSGD Message file decompiler **********
;
; Input filename           w\brz.msg
; MSG File Version:        2
; Component Identifier:    BRZ
; Number of messages:      46
; First message number:    0
;
; ******************* Country Info *******************
;
; Bytes per character:       1
; Country Code:              0
; Language family ID:        0
; Language version ID:       0
; Number of codepages:       1
; Codepage 1        0x352 (850)
;
; File name:                 brz.msg
;
; ** No extended header **
~~~~
This file is from the _IBM Token-Ring Network 16/4 Adapter II NDIS Driver_ package. As a note, I found the same 0x1A final byte in the help file, brzh.msg. I guess it was some type of compiler error.  
  
As a final note, why did the decompiler not error on this bug? Easy, it found the 0x0D 0x0A and then the 0x1A byte. It looked like a continuation line. A 0x0D 0x0A was not found after the 0x1A, so it got tagged with a %0 and became part of the final message.  
  
[Return to Home](Home) 