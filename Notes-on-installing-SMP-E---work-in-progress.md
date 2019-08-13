The files in the build were AZWE002.....   manually renamed to

AZWE001.pax.Z
AZWE001.readme.txt

sftp to z/OS. 
 
`sftp> lls    `   
`AZWE001.pax.Z		AZWE001.readme.txt   `   
`sftp> put AZWE001.pax.Z    `   
`Uploading AZWE001.pax.Z to /zaas1/zowe/AZWE001.pax.Z  `   
`AZWE001.pax.Z                                   100%  622MB   7.6MB/s   01:21`    
`sftp> put AZWE001.readme.txt   `   
`Uploading AZWE001.readme.txt to /zaas1/zowe/AZWE001.readme.txt   `   
`AZWE001.readme.txt                              100% 9301   864.1KB/s   00:00`   
`sftp>  `   

The AZWE001.readme.txt is now in the wrong codepage and needs conversion.
exit sftp and open ssh.  cd into the folder where you transferred AZWE001.* files 

`iconv -f ISO8859-1 -t IBM-1047 AZWE001.readme.txt > AZWE001.readme.EBCDIC `

The file AZWE001.readme.EBCDIC contains JCL so this needs copying into a data set member

`tsocmd oget " 'AZWE001.readme.EBCDIC' WINCHJ "`

Create a folder to hold the runtimes

`mkdir -p /tmp/usr/lpp/zowe/SMPE`

Create a working folder into which you will unpax the AZWE001.pax.Z, e.g.
`/zaas1/zowe/tmp`
and unpax the contents of AZWE001.pax.Z into here
`pax -rvf ../AZWE001.pax.Z`

Edit the data set member.  Comment out/remove the first 216 lines and edit what should now be the first line

`//GIMUNZIP EXEC PGM=GIMUNZIP,REGION=0M,COND=(0,LT) `   

to be 

`//GIMUNZIP JOB PGM=GIMUNZIP`   

Update @zsf_path to be the folder where you unzipped AZWE001.pax.Z into

`// PATH='@zfs_path@/'`
becomes
`// PATH='/zaas1/zowe/tmp'`

Update @PREFIX@ to be an HLQ, e.g. ZOE

`newname="@PREFIX@.ZOWE.AZWE002.SMPMCS"/>`
becomes
`newname="ZOE.ZOWE.AZWE002.SMPMCS"/>`

repeat for the lines
`newname="@PREFIX@.ZOWE.AZWE002.F1"/>`
`newname="@PREFIX@.ZOWE.AZWE002.F2"/>`
`newname="@PREFIX@.ZOWE.AZWE002.F4"/>`

Submit the job and it will create the SMP/E data sets

`ZOE.ZOWE.AZWE002.F1`  
`ZOE.ZOWE.AZWE002.F2`  
`ZOE.ZOWE.AZWE002.F4`  
`ZOE.ZOWE.AZWE002.SMPMCS`   

The F1 contains all of the JCL jobs that need to be tailored and run




