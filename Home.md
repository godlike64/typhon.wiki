# Design Ideas/Requirements/blunt maybe's/desires:
## View from the ISS:

>     | [Secure File | <----> | Storage | <----> | Server | <----> | Clients |

- [[Secure File|Secure-File]] is, well.. a secure file. The file needs some kind of format that allow each entry have metadata for the user/passwd, Multilevel of security access, and reference information of what are used this password, not much more fancy stuff. It's a good idea to have some kind of version history of each entry?
- [[Storage|Storage]] will contain a secured file with the information over: Disk, encrypted disk, encrypted fs, ftp, webdav, Google drive, dropbox, remote share, etc the "encrypted" part in this is an extra, the file format that we're going to use needs to be secure scrambling the data. The Communication to remote or api based storage needs to be secure if the protocol give us that option.
- [[Server|Server]] is a simple instanse on AWS, GAE. openshift, Your own virtual/physical Server/container, or a simple localhost instance, It will make the hard work: AAA for each secure file used, work the CRUD for the entries that the Clients send, manage the metadata. The comunicaction with the client goes over HTTPS, REST based maybe?
- [[Clients|Clients]] are multiple browsers, browsers pluings, html5 apps, GUI/TUI client, commandline clients, and any other modern thingy that connect and use the server, the access to the same file require the availability of simultaneous clients coordination.