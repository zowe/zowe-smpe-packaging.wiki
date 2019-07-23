The files in the build were AZWE002.....   manually renamed to

AZWE001.pax.Z
AZWE001.readme.txt

sftp to z/OS.  The AZWE001.readme.txt is now in the wrong codepage and needs conversion

`iconv -f ISO8859-1 -t IBM-1047 AZWE001.readme.txt > AZWE001.readme.EBCDIC `

The file AZWE001.readme.EBCDIC contains JCL so this needs copying into a data set member

`tsocmd oget " 'AZWE001.readme.EBCDIC' WINCHJ "`

