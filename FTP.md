## File Transfer Protocol (FTP) 

### Introduction: 
FTP has been removed from Google Chrome and Mozilla Firefox as of 2021. There were many reasons for this; security issues, clunky interfaces, and improved versions of FTP. Security issues were a big problem. FTP doesn’t have any built-in encryption, like HTTPS does. So there were a lot of opportunities for cyber criminals to prowl in traffic . Without any encryption, FTP would leave you vulnerable to viruses, worms, trojans, ransomware, spyware, and adware. HTTPS can perform the same operation that FTP can, but it's a lot safer. It has encryption so it is more secure. FTP is still used, but usually only in-network behind the scenes work such as banking services.    

When there is a FTP interaction, there needs to be a remote host (usually a server, has the files) and a local host (often referred to as the client, requesting the files). Both hosts need to be connected to the same network for FTP to work. In order for a successful FTP interaction, the server that has the files needs to be set up to run FTP. The local host needs to have FTP software already installed on the computer. 

### Technicalities:   
FTP uses a client-server protocol that needs two channels to communicate between the client and the server. To connect to the FTP server, a user will have to log into a FTP server, or sometimes the server will run on a model known as [anonymous FTP](https://www.ibm.com/docs/en/i/7.2?topic=i-configuring-anonymous-ftp) that doesn’t need an ID or password. Anonymous FTP is risky due to security issues and is not an often used FTP. Once the client is logged onto the FTP server, the client and server can begin communication. Communication is done via two channels, a command and data channel. 

The command channel allows the client to request which files they want. The data channel is used to actually transfer the files from the server to the client. Port 21 and port 20 are used for these two channels, respectively. Using the command channel, the client requests to download a file. If authorized, the server will then send the data requested to the client through the data channel. Other uses of FTP include uploading, deleting, renaming, and moving files on the server, which can all be done through ports 21 and 20.


### Active and Passive Mode:
A FTP server can be put into two different modes by an admin. Active mode and passive mode. Active mode is usually the default mode already activated, simply because it is the original mode for FTP. Passive mode is different from active mode because the client initiates all of the connections. The client will send a PASV signal to the FTP server, after initially connecting to the FTP server, just like in active mode. Then the FTP server will send the client a port number to connect to for the data channel connection. Connection issues due to firewalls are not a problem when using passive mode. The PASV signal allows the client to initiate the data channel connection, which won’t upset any client side firewall. Active mode isn’t used as much as passive mode because it can cause issues if the client machine has a firewall installed. This is due to the fact that the server is initiating connection for the data channel. Although, the use of passive mode can cause complications for the FTP server side firewall.

### References: 
Bhushan, A. K. (1971, April 1). File transfer protocol. RFC Editor. Retrieved November 2, 2022, from https://www.rfc-editor.org/rfc/rfc114

Chapter 22. FTP. (n.d.). Retrieved November 2, 2022, from https://web.mit.edu/rhel-doc/5/RHEL-5-manual/Deployment_Guide-en-US/ch-ftp.html

Configuring anonymous file transfer protocol. (n.d.). Retrieved November 2, 2022, from https://www.ibm.com/docs/en/i/7.2?topic=i-configuring-anonymous-ftp
 
Kennedy, T. (n.d.). History of FTP. Retrieved November 2, 2022, from https://www.cs.odu.edu/~tkennedy/cs300/development/Public/M04-HistoryOfFileTransferProtocol2/index.html
 
Kerner, S. M., & Burke, J. (2021, May 6). What is FTP? file transfer protocol explained. SearchNetworking. Retrieved November 2, 2022, from https://www.techtarget.com/searchnetworking/definition/File-Transfer-Protocol-FTP#:~:text=Although%20many%20file%20transfers%20can,new%20applications%20via%20web%20browsers
 
Nabakwe, N. (2021, February 2). Is it bad that Google is removing FTP from Chrome? Auslogics Blog. Retrieved November 2, 2022, from https://www.auslogics.com/en/articles/is-it-bad-that-google-removes-ftp/
 
Villanueva, J. C. (n.d.). Active vs. passive FTP simplified: Understanding FTP ports. JSCAPE. Retrieved November 2, 2022, from https://www.jscape.com/blog/active-v-s-passive-ftp-simplified#:~:text=A%20typical%20FTP%20session%20operates,is%20used%20for%20transferring%20data