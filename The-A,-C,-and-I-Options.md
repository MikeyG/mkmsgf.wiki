These options are not documented to my knowledge, so they were some internal use options.  
  
What I do know:  
- The /A option produces a message file to include in an ASM file.
- The /C option produces a message file to include in an C file.
- The /I option is used for the above options to find include file(s)
  
Here are some include files from MKMSGF disassembly:
~~~~
dseg02:00020698 aBasemid_inc    db 'BASEMID.INC',0   
dseg02:000206A4 aUtilmd_inc     db 'UTILMD*.INC',0    
dseg02:000206B0 aBasemid_h      db 'BASEMID.H',0      
dseg02:000206BC aUtilmd_h       db 'UTILMD*.H',0      
~~~~

I do not know what the UTILMD* files are or where to find them. I did finally figure out the basemid.* files because running MKMSGF picked up the OW basemid.h (base message ID) header. Anyway, here is how it works (using the example txt file input) with a custom basemid.h like this:
~~~~
#define  MSG_FILE_NOT_FOUND         100
#define  MSG_BLANK_NOT_USED1        101
#define  MSG_USAGE_MESSAGE          102
#define  MSG_BLANK_NOT_USED2        103
#define  MSG_FILE_COPIED            104
#define  MSG_DATA_WARNING           105
#define  MSG_BLANK_NOT_USED3        106
#define  MSG_BLANK_NOT_USED4        107
#define  MSG_APPLY_PATCHES          108
#define  MSG_DIVIDE_OVERFLOW        109
#define  MSG_PROMPT_TEST            110
#define  MSG_END_TEST_1             111
#define  MSG_END_TEST_2             112
#define  MSG_END_TEST_3             113
#define  MSG_END_TEST_4             114

~~~~
The define text must start with MSG_, the number matches the message text file, and the header file needs a blank line at the end (or the final record will be corrupt). The result is each message of the format:  
   
Public Label  
WORD MSG SIZE | Message | 0x00   
  
Here is the output:  
~~~~
; Message data area                     
	PUBLIC	_TXT_MSG_FILE_NOT_FOUND
_TXT_MSG_FILE_NOT_FOUND	LABEL	WORD
		DW	END_MSG_FILE_NOT_FOUND - _TXT_MSG_FILE_NOT_FOUND - 2
		DB	'MAB0100: '
		DB	'File not found',0DH,0AH
END_MSG_FILE_NOT_FOUND		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_BLANK_NOT_USED1
_TXT_MSG_BLANK_NOT_USED1	LABEL	WORD
		DW	END_MSG_BLANK_NOT_USED1 - _TXT_MSG_BLANK_NOT_USED1 - 2
		DB	'MAB0101:
'
		DB	'
'
END_MSG_BLANK_NOT_USED1		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_USAGE_MESSAGE
_TXT_MSG_USAGE_MESSAGE	LABEL	WORD
		DW	END_MSG_USAGE_MESSAGE - _TXT_MSG_USAGE_MESSAGE - 2
		DB	'MAB0102: '
		DB	'Usage: del [driv'
		DB	'e:][path] filena'
		DB	'me',0DH,0AH
END_MSG_USAGE_MESSAGE		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_BLANK_NOT_USED2
_TXT_MSG_BLANK_NOT_USED2	LABEL	WORD
		DW	END_MSG_BLANK_NOT_USED2 - _TXT_MSG_BLANK_NOT_USED2 - 2
		DB	'MAB0103:
'
		DB	'
'
END_MSG_BLANK_NOT_USED2		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_FILE_COPIED
_TXT_MSG_FILE_COPIED	LABEL	WORD
		DW	END_MSG_FILE_COPIED - _TXT_MSG_FILE_COPIED - 2
		DB	'%1 files copied',0DH,0AH
END_MSG_FILE_COPIED		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_DATA_WARNING
_TXT_MSG_DATA_WARNING	LABEL	WORD
		DW	END_MSG_DATA_WARNING - _TXT_MSG_DATA_WARNING - 2
		DB	'MAB0105: '
		DB	'Warning! All dat'
		DB	'a will be destro'
		DB	'yed!',0DH,0AH
END_MSG_DATA_WARNING		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_BLANK_NOT_USED3
_TXT_MSG_BLANK_NOT_USED3	LABEL	WORD
		DW	END_MSG_BLANK_NOT_USED3 - _TXT_MSG_BLANK_NOT_USED3 - 2
		DB	'MAB0106:
'
		DB	'
'
END_MSG_BLANK_NOT_USED3		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_BLANK_NOT_USED4
_TXT_MSG_BLANK_NOT_USED4	LABEL	WORD
		DW	END_MSG_BLANK_NOT_USED4 - _TXT_MSG_BLANK_NOT_USED4 - 2
		DB	'MAB0107:
'
		DB	'
'
END_MSG_BLANK_NOT_USED4		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_APPLY_PATCHES
_TXT_MSG_APPLY_PATCHES	LABEL	WORD
		DW	END_MSG_APPLY_PATCHES - _TXT_MSG_APPLY_PATCHES - 2
		DB	'Do you wish to a'
		DB	'pply these patch'
		DB	'es (Y or N)? '
END_MSG_APPLY_PATCHES		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_DIVIDE_OVERFLOW
_TXT_MSG_DIVIDE_OVERFLOW	LABEL	WORD
		DW	END_MSG_DIVIDE_OVERFLOW - _TXT_MSG_DIVIDE_OVERFLOW - 2
		DB	'MAB0109: '
		DB	'Divide overflow',0DH,0AH
END_MSG_DIVIDE_OVERFLOW		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_PROMPT_TEST
_TXT_MSG_PROMPT_TEST	LABEL	WORD
		DW	END_MSG_PROMPT_TEST - _TXT_MSG_PROMPT_TEST - 2
		DB	'Prompt with no 0'
		DB	' at end',0DH,0AH
END_MSG_PROMPT_TEST		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_END_TEST_1
_TXT_MSG_END_TEST_1	LABEL	WORD
		DW	END_MSG_END_TEST_1 - _TXT_MSG_END_TEST_1 - 2
		DB	'Info with 0 at e'
		DB	'nd'
END_MSG_END_TEST_1		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_END_TEST_2
_TXT_MSG_END_TEST_2	LABEL	WORD
		DW	END_MSG_END_TEST_2 - _TXT_MSG_END_TEST_2 - 2
		DB	'MAB0112: '
		DB	'Warn with 0 at e'
		DB	'nd'
END_MSG_END_TEST_2		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_END_TEST_3
_TXT_MSG_END_TEST_3	LABEL	WORD
		DW	END_MSG_END_TEST_3 - _TXT_MSG_END_TEST_3 - 2
		DB	'MAB0113: '
		DB	'Err with 0 at en'
		DB	'd'
END_MSG_END_TEST_3		LABEL	WORD
		DB		0
	PUBLIC	_TXT_MSG_END_TEST_4
_TXT_MSG_END_TEST_4	LABEL	WORD
		DW	END_MSG_END_TEST_4 - _TXT_MSG_END_TEST_4 - 2
		DB	'MAB0114: '
		DB	'Hlp with 0 at en'
		DB	'd '
END_MSG_END_TEST_4		LABEL	WORD
		DB		0

~~~~
  
The /A option works the same way using the example basemid.inc file. That is all I will do right now, I do not have a reason to use these options.   
  
[Return to Home](Home)  