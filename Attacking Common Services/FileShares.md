# Attacking File Sharing Services

- To be successful at attacking a service, we need to know its purpose, how to interact with it, what tools we can use, and what we can do with it.
- In the past, businesses used only internal services for file sharing, such as SMB, NFS, FTP, TFTP, SFTP
- As cloud adoption grows, most companies now also have third-party cloud services such as Dropbox, Google Drive, OneDrive, SharePoint, or other forms of file storage such as AWS S3, Azure Blob Storage, or Google Cloud Storage.

### Server Message Block (SMB)
- Commonly used in Windows networks (we will see "share folders"). Can interact by using GUI, CLI, or tools.

#### SMB Interaction via GUI
1. On a windows GUI, we can press ```[WINKEY] + [R]```. This will open the run dialog box, into which we can type the share location (e.g., \\10.30.10.137\Finance\). If the shared folder allows anonymous authentication, or we happen to be authenticated as a user with privileges to that shared folder, we will view the contents with no auth request.

#### SMB Interaction via CMD
1. dir (e.g., "dir \\10.30.10.137\finance\")
2. The command net use connects a computer to or disconnects a computer from a shared resource. It can also display information about computer connections. We could use it to connect to a file share and map its content to the drive letter "n"  (e.g., "net use n: \\10.30.10.137\finance"). We can also provide a username and password for authenticated shares.
3. Example command of how to find out how many files are contained in a sharefolder and its subdirectories: ```dir n: /a-d /s /b | find /c ":\"```
4. Example command to identify files that have the string "cred" in their name: ```dir n:\*cred* /s /b```
5. Findstr command allows us to search for a specific word within a text file (e.g., ```findstr /s /i cred n:\*.*```)
6. Findstr docs/examples -- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr#examples
