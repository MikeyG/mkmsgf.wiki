To test MKMSGD, I decompiled several core OS/2 (ECS/ArcaOS) MSG files. I started by thinking, all these MSG files must follow the documentation. I was surprised and here are some of the diversions. Why am I adding this page? Well, there are so many variations the decompiler can only work according to what the documents outline.    
  
## UCDFS.MSG  
This one has space for 302 messages, but only a few spaces are used. Rather than fill the spaces with a message type '?', all the unused spaces are marked E as Errors.
~~~~
*********** Header Info ***********

Input filename         UCDFS.MSG
Component Identifier:  CDU
Number of messages:    301
First message number:  1000
OffsetID:              1  (Offset uint16_t)
MSG File Version:      2
Header offset:         0x1F (31)
Country Info:          0x279 (633)
Extended Header:       0x00 (0)
Reserved area:         00 00 00 00 00

*********** Country Info  ***********

Bytes per character:       1
Country Code:              0
Language family ID:        0
Language version ID:       0
Number of codepages:       1
0x352 (850)
File name:                 ucdfs.mus

** No an extended header **

~~~~
## OSO001.MSG
This is a big file as far as message files. This is the hex dump of the MSG file:
~~~~
66 20 74 68 65 20 61 62 6F 76 65 20 6F 70 74 
69 6F 6E 73 2E 0D 0A 0D 0A 00 2E 01 00 00
~~~~
This is the last message at the end of the file. Note the 0D 0A 0D 0A bytes, the first 0D 0A is at the end of the message line and the second 0D 0A would add a blank line. The final four bytes: 
{2E 01 00 00} are the extended header.  
  
Hold on! Did you see that 0x00 byte in the 5th position from the end? Yeah, it should not be there, but it is present. 


## OSO001H.MSG  
Somewhat like UCDFS.MSG above, several empty message spaces that do not use '?'. Instead, the empty messages are (as an example):  
  
~~~~
SYS3490H: 
SYS3491H: 
SYS3492H: 
SYS3493H: 
SYS3494H: 
~~~~
## ULSACT01.MSG -- ULSCAU01.MSG -- ULSDET01.MSG -- ULSERR01.MSG
Okay, one more because I thought it was interesting. All four files end with empty messages, so it should be: ? \<LF> \<CR> or `3F 0D 0A`  
  
Instead they end: `3F 0D 0A 0D 0A 1A`  
  
So there is an extra 0D 0A and I have no idea where the 1A would come from.  
  
  
