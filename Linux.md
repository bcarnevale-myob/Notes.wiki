## About Linux

- An operating system established in the mid 1990s
- Android is powered by Linux
- Linux OS is comprised of
  1. Bootloader
      - Software that manages the boot process of your computer
      - Software that runs pre-kernel, tells which kernel to run
  2. Kernel
      - The core system that manages the CPU, memory and peripheral devices
      - The lowest level of the OS
  3. Init System
      - Sub-system that bootstraps the user space and is charged with controlling daemons
      - Manages the boot process once it is handed over from the Bootloader
  4. Daemons
      - Background services (E.g. printing, sound) that start up during boot or after you log into the desktop
  5. Graphical Server
      - Sub-system that displays graphics on the monitor
      - AKA X server or X
  6. Desktop Environment
      - What the user interacts with
      - Each desktop environment includes built-in applications (E.g. file managers, web browsers, games)
  7. Applications
      - Software titles that can be easily installed
      - Most Linux distributions include App Store-like tools (E.g. Ubuntu Linux has Ubuntu Software Centre) 

### Why Linux?

- One of the most reliable computer ecosystems
- Zero cost of entry
- Less vulnerable to attacks
- Open source

### Distributions (or Distro's)

- Different versions to suit different users
- Popular distro's include
  - Linux Mint
  - Ubuntu
  - Fedora

## 1. Linux Basics
The shell is a program that receives commands from the user and gives it to the OS to process and then shows an output.

### Basic Commands
**pwd**: gives the absolute path (path from the root)

**ls**: gives a list of the files that are in the current directory

**cd**: to change the current directory you are in. Use '\' if there is a space between the name of the directory

**mkdir**: to create a new directory

**rmdir**: to remove an empty directory 

**rm**: to delete a directory containing files, use **rm -r** to remove just the directory

**touch**: to create a file

**man**: to know more about a command and how to use it

**-help**: shows which commands can be used

**cp**: copies the file in the path of the first arguments to the path of the second argument

**mv**: moves the file in the path of the first arguments to the path of the second argument

**locate**: locates the file in the Linux system. Use **-i** ignore the case. Use **(*)** at the start of a word to locate a file containing more than one word

**echo**: moves text into a file. Use **>> newfilename** to add the text to the file

**cat**: displays the contents of the file

**nano, vi, jed**: already installed text editors

**sudo**: stands for SuperUser Do. If you want something done with admin or root privileges

**df**: see available disk space. Use **-m** for it to be shown in megabytes

**du**: to know the disk usage of your system. Couple it with the name of a file to show the disk usage of that file

**ls -lah**: to see the file sizes of all files in a directory

**tar**: to work with tarballs (archiving files - making a bunch of files one). It is couples with many different arguments

**zip, unzip**: to archive and compress and then extract files

**uname**: show information about the Linux distro system being used. Add **-a** to print the information about the system

**apt-get**: to install packages. Requires root privileges. E.g. **sudo apt-get install jed**

**chmod +x**: to make a file executable and change the permissions granted to it in the Linux

**hostname**: outputs your hostname. Adding **-I** gives your IP address

**ping**: check your connection to a server

**dig <url> +trace**: shows all calls made

### dir Structure

**/**: the root directory

**/bin**: essential user Binaries

**/sbin**: essential system admin Binaries

**/boot**: static boot files

**/cdrom**: historical mount point point for CD-ROMS. Temporary location for CD-ROMs inserted in the system

**/dev**: device files. Special files that represent devices, they are not actual files 

**/etc**: system-wide configuration files

**/home**: home folder for each user. Contains user's data files and user-specific config files. Each user only has write access to their home directory

**/lib**: essentials shared libraries. Contains libraries needed by the essential binaries

**/lost+found**: recovered files. If the file system crashes, a file system check is performed at next boot. Any corrupted files will be placed here

**/media**: removable media. Contains subdirectories where removable media devices inserted into the computer are mounted.

**/mnt**: temporary mount points. Where system admins mount temporary file systems while using them

**/opt**: optional packages. Contains subdirectories for option software packages

**/proc**: kernel and process files. Contains special files that represent system and process information

**/root**: root home directory. Home directory for the root user (not to be mistaken with **/** which is the system root)

**/run**: application state files. A standard place for applications to store transient files they require such as sockets

**/selinux**: SELinux virtual file system. If the distro uses SELinux for security, this contains special files used by it

**/srv**: service data. Data for services provided by the system

**/tmp**: temporary files. Generally deleted whenever your system is restarted or by other utilities such as tmpwatch

**/usr**: user binaries and read only data. Contains applications and files used by users as opposed to applications and files used by the system

**/var**: variable data files. Writeable counterpart of the /usr directory

### Permissions

**Read (r)**: open and read the file, also list its contents

**Write (w)**: modify contents of the file (on a directory it allows you to add, remove, rename files stored in the directory)

**Execute (x)**: means it can be run

**-**: no permission

**Order of permissions**: `user` `group` `all`. E.g. `rw-rw-r--` means the owner 'Home' and group members can read and write but not execute. The rest of the world can only read the file

### Storage

- Block storage is another name for _block device_
  - Piece of hardware that is used to store data
  - The Kernel interfaces with the hardware by referencing fixed-size blocks (chunks of space)
  - Like an extension of the current filesystem tree
- Disk partitions
  - A section of the storage drive that can be treated in the same way as the drive itself
  - A way to segment available space 
  - Allows the ability to segment for easy upgrading, multiple operating systems, swap space and specialise filesystems
- Partitioning formats
  1. MBR (Master Boot Record)
      - traditional option
      - cannot be used for disks over 2TB
      - max four partitions
  2. GPT (GUID Partition Table)
      - many partitions per disk
      - usually only limited by the OS
- Formatting and filesystems
  - For the drive to be able to use a disk, it must be formatted
  - **Formatting**: the process of writing a filesystem to the disk and preparing it for file operations
  - **Filesystems**: system that structure data and controls how information is written to and retrieved from the underlying disk
  - No filesystem means you cannot use the storage device for file-related operations
  - There are many different file systems

## 2. Linux Networking

- **etc/hosts**: local files to map hostnames to IP addresses
- **etc/resolv.conf**: configuration file for the DNS resolver

### IPs

- **Internet Protocol**: the method or protocol by which data is sent from one computer to another on the internet
  - Rules for exchanging messages between computers across a single network or a series of interconnected networks using the IP Suite (TCP/IP)
  - Delivery of datagrams from the source host (source computer) to the destination host (receiving computer)
  - Connectionless protocol - circuit to receiver does not need to be set up before transmission
- **IP Address**: numerical label assigned to each device connected to a computer network that uses IP for communication
  - A way for computers and other devices to communicate using IP addresses to identify each other on the internet
  - IPv4: An addressing system that is a sequence of four sets of numbers separated by dots
  - IP address has two components <network><host>
    - Subnetting divides the host part <network><subnet><host>

### Netmasks

- **Mask**: a special value that acts as a data filter
  - Reveals, conceals and alters digital information
  - Masks an IP address (sets network bits to all "1" and host bits to all "0")
- 32-bit binary mask used to divide an IP address into subnets and _specify the networks available hosts_
  - **A method to define a range of IP addresses**
- Two possible addresses represented as the final byte are always pre-assigned and unavailable for custom assignment
  - The "0" address is assigned to a network address
  - The "255" address is assigned to a broadcast address
- _Reason_: IPv4 address exhaustion

### CIDR (Class Inter-Domain Routing)

- A way to allow more flexible allocation of IP addresses
- <IP Address>/<IP Network Prefix>
  - IP network prefix determines how many IP addresses within a particular host section
    - Another way of representing a netmask

### DNS (Domain Name System)

- Searching for a website in a browser
  1. Local cache check: Browser and OS check their cache first to see if they know the IP address of the domain
      - Time to Live setting: sets how long an IP should be stored for
  2. Recursive DNS server: ISP (internet service provider) assigns us their default DNS servers. DNS then checks it's cache
  3. Root name servers redirects the request to the name servers for your TLD (top level domain, e.g. .COM)
      - Root server sits at the top of the DNS hierarchy (a gatekeeper)
      - Coordination of TLDs belong to the ICANN (Internet Corporation for Assigned Names and Numbers)
      - TLDs include .NET .ORG .EDU etc
  4. TLD servers
      - Each domain ending (E.g. .COM .ORG) has it's own name servers
      - Finds the authoritative name servers through the domain registrar
  5. Name server gives resolver the IP address of the domain
      - Usually there is more than one name server attached to any domain name, increasing the DNS zone availability
      - Any name server could be queried, the workload is distributed 
  6. Resolver gives the OS the IP address of the domain
  7. The OS sends the IP address to the browser
  8. The browser loads the HTML

[What happens when you hit enter on a URL](https://medium.com/@maneesha.wijesinghe1/what-happens-when-you-type-an-url-in-the-browser-and-press-enter-bb0aa2449c1a)

### HTTP

- Hyper Text Transfer Protocol
- Communication between web clients (browsers) and web servers
  - Client sends a HTTP request to the web
  - Server returns a HTTP response (output) to the browser
  - E.g. browser requests a HTML page, server returns a HTML file
- _Static web server_: server sends files "as-is" to your browser
- _Dynamic web server_: application server updates hosted files before sending them to browser 
- _Options HTTP request_: returns data describing what other methods and operations the server supports

### OSI

- Open Systems Interconnection
- Reference model for how applications communicate over a network
- Seven layers of the OSI model
  - SEVEN. Application: Enables user to interact with the application or network
  - SIX. Presentation: Translates or formats data for the application layer
  - FIVE. Session: Set up, terminates and coordinates communication between applications
  - FOUR. Transport: Responsible for transferring data across a network (E.g. TCP)
  - THREE. Network: Move data through the networks with correct network addresses
  - TWO. Data-Link: Protocol layer in a program that handles the moving of data into and out of a physical link in a network
  - ONE. Physical. Transports data using interfaces, sending computer bits from one device to another along the network

### TTL

- Time to live: how long DNS information should be cached
- When to keep TTL's _short_
  - If there is a rule applied to the record that dynamically updated an endpoint (they would receive an unavailable endpoint until the cache refreshes)
  - For critical records
  - When making record changes
  - When user's location impacts the endpoint
- When to make TTL's _long_
  - The more the authoritative name server is queried the more it will cost, therefore have longer TTL
  - When you have a MX record, DKIM and SPF record or TXT record
  - Records that point to a web server or CDN, A and CNAME record

### UDP v TCP

- UDP = connectionless
  - Message transport > one program can send a load of packets to another 
  - Fast efficient transmission
  - Small queries, lots of clients
  - Used by DNS
  - No order of data packets
  - No guarantee the packets sent are reached
- TCP = connection orientated
  - Message makes its way from one computer to another
  - High reliability requirement
  - Transmission time is not critical
  - Arranges data packets in an order specified
  - Used by HTTP, HTTPs
  - Guarantee data transferred remains in same order which it is sent

## Three Way Handshake

- Way to establish a connection 
1. Client send SYN data packet
2. Target returns a confirmation receipt - SYN/ACK packet
3. Client responds with a ACK packet