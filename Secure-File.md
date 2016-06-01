# Secure File
**_WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP_**  
WORK IN PROGRESS - WORK IN PROGRESS - WORK IN PROGRESS  
**_WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP-WIP_**  
## Secure File workflow:
For each user of the file we need to derivate 3 Keys:  
1 File Access Key: Allow the user to decrypt the file.  
2 User Key: Identify the user Itself, allow the access to the Group Key, and allow to write new content.  
3 Group key: Key used to decrypt the saved entries.  

TODO: add the encryption sequence here to better understand the file structure

## Format description

>  |  Header  |
>  
>  | AAA Data |
>
>  |   Data   |

### Header
Ident-String  
Version  
Last Time Opened (Nanosecond timestamp or better)  
Full file Checksum (sha-512)  
Header Checksum (sha-512)  
Allowed Multiuser
AAA Data Offset  
AAA Data Checksum (sha-512)  
  
If the Multiuser is No, We can handle this in two ways:  
1) AAA Data Offset = 0 / AAA Data Checksum = NULL (?)  
2) Keep AAA Block, with a single Group Key  
If we use 1 there is no chance to convert to multiuser any file
If we use 2 we can go back and forward with the multiuser conversion.

### AAA Data
User (1)  
User Key (1)  
Data Offset (1)  
Data Checksum (sha-512) (1)  
Group key (2) (1)  
  
### Data
GroupName (2) (1)  
EntryName (3) (2) (1)  
Stored User (3) (2) (1)  
Stored Password (3) (2) (1)  
Entry Metadata (3) (2) (1)  
  