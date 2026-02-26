# Description
Hi, intrepid investigator! 📄🔍 You've stumbled upon a peculiar PDF filled with what seems like nothing more than garbled nonsense. But beware! Not everything is as it appears. Amidst the chaos lies a hidden treasure—an elusive flag waiting to be uncovered.
Find the PDF file here Hidden Confidential Document and uncover the flag within the metadata.
# Hints:
### 1. Don't be fooled by the visible text; it’s just a decoy!
### 2. Look beyond the surface for hidden clues

# Solve:

```
a@a:exiftool confidential.pdf
ExifTool Version Number         : 12.76
File Name                       : confidential.pdf
Directory                       : .
File Size                       : 183 kB
File Modification Date/Time     : 2025:11:07 19:17:37+00:00
File Access Date/Time           : 2026:02:26 15:21:42+00:00
File Inode Change Date/Time     : 2026:02:26 15:21:42+00:00
File Permissions                : -rwxrwxrwx
File Type                       : PDF
File Type Extension             : pdf
MIME Type                       : application/pdf
PDF Version                     : 1.7
Linearized                      : No
Page Count                      : 1
Producer                        : PyPDF2
Author                          : cGljb0NURntwdXp6bDNkX20zdGFkYXRhX2YwdW5kIV9mOTQzMDBjNH0=
```

Auther is an Base64 
```
a@a:echo "cGljb0NURntwdXp6bDNkX20zdGFkYXRhX2YwdW5kIV9mOTQzMDBjNH0=" | base64 -d
picoCTF{puzzl3d_m3tadata_f0und!_f94300c4}
```