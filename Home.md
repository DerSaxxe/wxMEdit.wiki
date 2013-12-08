### [中文（简）](/hltj/wxMEdit/wiki/wxMEdit%E4%B8%AD%E6%96%87%EF%BC%88%E7%AE%80%EF%BC%89)
## wxMEdit
* wxMEdit is a cross-platform Text/Hex Editor written in C++ & wxWidgets.
* wxMEdit is a fork of [MadEdit](http://sourceforge.net/projects/madedit/) which has been discontinued.
* wxMEdit can edit files in Text/Column/Hex modes, and supports many useful functions, e.g. SyntaxHighlightings, WordWrap, Encodings (UTF8/16/32,ISO-8859-x,CP125x,KOI8,Big5,GB18030...) and WordCount. 
* The purpose of this project is to provide a continually maintained text/hex editor with bug fixes, improvements and refactor.

## Mainly Changes from MadEdit 0.2.9 ==
* Improved encoding support.
  * Added new encodings: ISO-8859-16, Windows-1258, CP850, CP852, CP855, CP866, KOI-R, KOI-U, GB18030.
* Improved Mac OS X support.
* Improved encoding detection support.
* Redesigned dialogs with Code::Block wxSmith.
* Updated translations.
  * Added Spanish translation.
* Fixed many crashes and other bugs.
* Improved build and packaging configurations.
See [ChangeLog](/hltj/wxMEdit/blob/master/ChangeLog) for more changes.

## Features
* wxMEdit can run under MS-Windows, Linux, FreeBSD and Mac OS X platforms.
* Edits files in Text, Column and Hex modes.
* In Hex-Mode, wxMEdit can open large files which size is up to 32GB (INT_MAX*16).
* Users can change the encoding of files at runtime like Web-Browsers.
* Supports many encodings, e.g. Unicode(UTF-8, UTF-16/32 with Little or Big Endian), ISO-8859-1~16, Windows-1250~1258, KOI8-R/U, GBK, Big5 and Windows-31J etc.
* Supports non-BMP Unicode Characters Such as CJK Ext-B/C/D, Miao Letters, Mathematical Alphanumeric Symbols, Musical Symbols, Emoji, etc.
* If users input a character that is not supported by current encoding, this character will be converted to Unicode escape format (only code point format supported currently).
* Regular Expression search & replace (by using Boost.Xpressive).
* Opens multiple files on single instance.
* Supports syntax-highlighting of many programming languages, e.g. awk, C/C++, CSS, diff/patch, D, DOS Batch Script, Flash ActionScript, HTML, Java, JavaScript, JSP, Lua, Pascal, PHP, Perl, Python, Ruby, UNIX Shell Script, x86 Assembly, XML, Fortran, TeX/LaTeX, Squirrel, C#, Visual Basic, ASP(VBScript), SQL, Verilog, VHDL.
* wxMEdit can view ASCII-Art files with appropriate monospace font e.g. Courier New under Windows/Mac OS X; Andale Mono, Courier, Menlo, Monaco under Mac OS X; Console and Fixed under Unix-like OS; DejaVu Sans Mono, Free Mono, Liberation Mono, etc.
