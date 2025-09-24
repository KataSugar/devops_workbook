# Advanced Module - DevOps Workbook

## Linux
### What kind of virtualization technologies are you familiar with?
- system virtualization (hypervisors): they allow multiple OS to run on the same physical hardware
   Bare metal: 
    Microsoft hyper-V, Kernel-based virtual machine, runs directly on hardware
    Itt közvetlenül a hardverre kerül a hypervisor, Ez a hypervisor felel a virtuális gépek (VM-ek) kezeléséért.
   Hosted: 
    Oracle Virtualbox, runs on top of an OS
    Itt először egy hagyományos operációs rendszer települ a gépre
    Ezután jön rá egy virtualizációs szoftver, mint pl. VirtualBox
    A VM-eket ez a szoftver futtatja az OS-en keresztül.
   hypervisor: software (or firmware) that allows multiple virtual machines (VMs) to run on a single physical machine. It manages and allocates hardware resources (CPU, memory, storage, etc.) to each VM.
   Each VM thinks it's running on its own separate computer, but it's actually sharing the same real hardware through the hypervisor.

Example: Microsoft Hyper-V
On Windows, Hyper-V is a Type 1 hypervisor, even though it feels like it's running inside Windows.

Technically, when you enable Hyper-V, Windows boots into a minimal hypervisor layer first, and then Windows itself becomes a "special" virtual machine (called the parent partition).

Other VMs are called child partitions.

So in this case, the OS includes and runs on top of the hypervisor, even though it doesn’t seem that way to the user.

### What command line text manipulation tools are you familiar with?
    cat: display, modify file content
    head - tail: show n lines head -n 10 file.txt
    sed:  find/replace, insert, delete sed 's/foo/bar/g' file.txt 
        sed 's/kutya/macska/' fajlok.txt =>  csak az első előfordulást cseréli soronként
        sed 's/kutya/macska/g' fajlok.txt  => minden előfordulást cserél
        sed -i ....  : nem csak megjelenít, hanem menti is a fileba a változást. Egyébként csak megjelenÍt
    sort: sort lines
    grep: search matching lines (regex supported) grep "error" log.txt
        minden sor, amiben a kifejezés szerepel
    diff: Compare two files line-by-line diff file1.txt file2.txt 
        megmutatja, miben tér el a két file (kiírja hogy melyik sor melyik fileban szerepel)
    cmp: Compare two files byte-by-byte 	cmp file1.bin file2.bin
        gyorsabb, azt mutatja meg ha valahol eltérnek a fileok (hányadik sor, hány bíte különbség)
### How would you schedule a command to run every Sunday at midnight?
    cron: built-in job scheduler on Unix/Linux systems.
    syntax: MIN HOUR DOM MON DOW COMMAND
    0 0 * * 0 your-command

    open cron tab: crontab -e
    0 0 * * 0 /path/to/your/command.sh

### How would you check the available resources (memory, disk space, CPU)?
    memory: free -h  (-h human readable) Shows used, free, total memory, and swap
            vmstat -s Detailed memory and system performance
    disk space: df -h  Shows how full each mounted filesystem is
                du -sh /path/to/folder Shows how much space a folder takes up.
    cpu: top  Shows running processes, CPU/memory usage
         htop Nicer, interactive version of top

    Windowson a WSL vagy GitBash éri el a parancsokat

    Memory(RAM): ideiglenes munkaterület (Random Access Memory)
    CPU:  Central Processing Unit Ez végzi a számításokat, futtatja a programok logikáját.Minél erősebb a CPU, annál gyorsabban tudja végrehajtani a műveleteket
    Disk Space: tárhely, állandó adattároló, Ez a merevlemez (HDD) vagy SSD, ahol minden adat hosszú távon tárolódik
    
### What are hard links and symbolic links?
    1. Symbolic Link (Szimbolikus link, alias "symlink" vagy "soft link")
        Olyan, mint egy parancsikon: Egy fájl vagy könyvtár útvonalára mutat.
        Ha az eredeti fájl törlődik, a symlink „megszakad” → dead link lesz

        ln -s eredetifajl.txt linkem.txt
        ls -l 
        lrwxrwxrwx 1 user user   14 Apr  6  linkem.txt -> eredetifajl.txt  (az l az elején mutatja h link)

    2. Hard Link
        Olyan, mint egy második név ugyanahhoz a fájlhoz:Nem egy útvonalat tárol, hanem ugyanarra az inode-ra (fájlrendszer objektumra) mutat. 
        Ha az eredeti fájlt törlöd, a hard link továbbra is működik – a fájl nem vész el, míg legalább egy link létezik hozzá.
        Ugyanaz a fájl tartalom, csak több néven.

        ln eredetifajl.txt hardlink.txt
        ls -li
        123456 -rw-r--r-- 2 user user 42 Apr 6  eredetifajl.txt
        123456 -rw-r--r-- 2 user user 42 Apr 6  hardlink.txt

### What are services in the context of Linux?
In Linux, services are background processes or programs that run continuously, typically starting when the system boots and often running until the system shuts down. These services provide essential system functionality such as networking, logging, database management, and web hosting etc

networking, cron, ssh, tűzfalkezelés, 

a legtöbb service mögött egy vagy több daemon fut – a service lényegében csak egy "kezelőkeret" a daemon számára.
daemon  = maga a háttérfolyamat, amit ez a service elindít

Daemon: A daemon is a type of service that runs in the background, usually without user interaction.
        typically start automatically when the system boots and continue running to perform their tasks until the system shuts down
        Daemons often have names that end with a d, like httpd (for Apache HTTP Server), sshd (for SSH), or crond (for cron jobs).

Service Management:
        Services are controlled and monitored using service management tools like systemd, init, and sometimes upstart, depending on the Linux distribution.
        systemd is the most common service manager on modern Linux distributions.

        Init: az egész rendszer első folyamata, ami a bootoláskor elindul. 
        elindítja a szükséges service-eket (hálózat, naplózás, bejelentkezés, stb.),
        karbantartja a háttérfolyamatokat,
        gondoskodik a rendszer szabályos leállításáról is.

Starting and Stopping Services:
sudo systemctl start <service-name>        sudo systemctl start sshd
sudo systemctl stop <service-name>

sshd.service = a systemd service, amit el tudsz indítani így:
sudo systemctl start ssh

Enabling and Disabling Services
sudo systemctl enable <service-name>
sudo systemctl disable <service-name>

Checking the Status of Services
sudo systemctl status <service-name>

Listing All Active Services
sudo systemctl list-units --type=service

common linux services: 
NetworkManager – Manages network connections.
sshd – Secure Shell Daemon (SSH) for remote access.
nginx – Nginx web server.
crond – Cron service for scheduled tasks.


### Describe the permission model of Linux! How would you make a file only readable and writable by its owner?
The permission model in Linux is based on a user-based access control system. It defines who can read, write, or execute a file or directory, and it's essential for maintaining security and managing access to resources
Users: Owner(user), group (group of users sharing same permissions), others (world)
File permissions: read r, write w, execute x

Permissions can be represented in two ways: symbolic (rwx) and numeric (octal).
symbolic: -rwxr-xr--
numeric: r = 4, w = 2, x = 1. Read + Write + Execute = 4 + 2 + 1 = 7 

change file permissions using the chmod command. chmod 600 file.txt
verify: ls -l file.txt

### What is the difference between Gi, Gb and GB?
The terms Gi, Gb, and GB are used to describe data sizes, but they refer to slightly different units based on different systems of measurement

Gi (Gibibyte): 
    A Gibibyte is part of the binary system and is used primarily in computing contexts where memory, disk space, and other system resources are measured in binary multiples.
    It is typically used when referring to memory or other storage devices in technical or computing contexts.

Gb (Gigabit): 
    A Gigabit is used for measuring data transfer speeds, like network speeds.
    1 Gb = 1,000,000,000 bits (10^9 bits), decimal system
    Internet speeds (e.g., 1Gbps, which refers to 1 gigabit per second).

GB (Gigabyte):
    A Gigabyte is commonly used in storage contexts (e.g., hard drives, SSDs, flash drives) and follows the decimal system, where each step in the units of data (kilobyte, megabyte, gigabyte, etc.) is based on powers of 10
    Size: 1 GB = 1,000,000,000 bytes (10^9 bytes), decimal system
    Disk storage sizes, file sizes, and data transfer sizes.

GiB vs. GB: A GiB is slightly larger than a GB. 1 GiB = 1,073,741,824 bytes, while 1 GB = 1,000,000,000 bytes. The difference comes from the binary vs. decimal systems.

Gb vs. GB: A Gb (Gigabit) is different from a GB (Gigabyte) in terms of both size and unit of measurement:
    1 GB = 8 Gb (since there are 8 bits in a byte).
    Gb is often used for speed measurements (e.g., network bandwidth), while GB is used for data size measurements.

### What are some well-known configuration files on a Linux OS?
In a Linux operating system, configuration files are crucial for defining system settings, managing user preferences, and customizing system behavior. These files typically reside in the /etc directory and are often text-based, making them accessible and editable by users and system administrators.

1. /etc/passwd: Stores basic user account information. like the username, user ID (UID), group ID (GID), home directory, and default shell.

2. /etc/shadow: Contains encrypted password information for user accounts, Stores passwords in an encrypted format

3. /etc/group: Defines groups of users.  Lists groups and their associated members (users)

9. /etc/crontab: Schedules system-wide cron jobs, Defines commands to run periodically, along with the user under which to run the command

10. /etc/sysctl.conf: Configures kernel parameters at runtime. Defines various kernel parameters that affect networking, memory management, etc.

17. /etc/motd:Displays a message of the day (MOTD) to users upon login.


### Explain the "set" builtin command and some of its most commonly used flags!
    The set command is a builtin command in the Bash shell (and many other shells) that allows you to control the behavior of the shell, set or unset shell options, or display the values of variables.

    set (without arguments): If you run the set command without any arguments, it will display the current values of all shell variables, environment variables, and shell options. The output can be quite long, listing all set variables and functions.

    flags: 
        -o: Enable or disable shell options. set -o option_name
        -e: Exit immediately if a command exits with a non-zero status (if any command fails). set -e
        -u: Treat unset variables as an error when substituting. This is useful to catch typos or       uninitialized variables. set -u
        -x: Print each command before executing it. This is useful for debugging scripts.
        -v: Print each shell input lines as they are read.

    check flags on a command: man <command>  pl man ls
    <command> --help
    whatis <command>
    info <command>


## Networking
### What is a MAC address?
    A MAC (Media Access Control) address is a unique identifier assigned to a network interface card (NIC) for use in communication within a network. It's a hardware address that operates at the data link layer of the OSI model.
    00:1A:2B:3C:4D:5E
    The MAC address serves several purposes:
    - Unique Identification: It ensures that every device in a network can be uniquely identified by its NIC.
    - Network Communication: In Ethernet networks, MAC addresses are used by switches and routers to direct data packets to the correct device.
    - Security: Some network security systems use MAC addresses to control access to a network by allowing or denying devices based on their MAC addresses.
### What is the difference between binding to 127.0.0.1 or 0.0.0.0?
Binding to 127.0.0.1 (Localhost)
    127.0.0.1 is the loopback address, also known as localhost.
    When you bind an application to 127.0.0.1, it will only be able to accept connections from the same machine
    The service will not be reachable from any other devices on the network. Only processes running on the local machine can connect to it.
 Binding to 0.0.0.0 (All Interfaces)
    0.0.0.0 is a special address that means "all IPv4 addresses on the local machine".
     it will listen for incoming connections on all network interfaces on the host, both local (127.0.0.1) and any network interfaces like Ethernet, Wi-Fi, etc.
     This means the service will be reachable not only from the local machine but also from other devices on the same network or, depending on the firewall and network configuration, from outside the network.
### What are the Layers of the OSI model?
Layer 7: Application: end-user applications interact with the network. It provides network services directly to the user.HTTP (web browsing), FTP (file transfer), SMTP (email), DNS (domain name resolution).

Layer 6: Presentation: Responsible for data translation, encryption, and compression. It ensures that data is in a format that can be understood by the application layer

Layer 5: Session: Manages sessions or connections between applications. It establishes, maintains, and terminates communication sessions.

Layer 4: Transport: Ensures end-to-end communication and error recovery. It is responsible for data segmentation, flow control, and reliable data delivery.

Layer 3: Network: Handles routing and forwarding of data packets between devices on different networks. It determines the best path for data to travel.

Layer 2: Data Link: Provides reliable transmission of data across a physical network link. It handles error detection and correction, as well as frame synchronization.

Layer 1: Physical: This layer deals with the physical connection between devices. It defines the hardware and the transmission medium (wires, fiber optics, radio waves, etc.)


### What is the difference between a router and a switch?
They both play important roles in managing data flow, but they operate at different layers of the OSI model and serve different purposes:
Router
    Layer: Operates at the Network Layer (Layer 3) of the OSI model.
    Function: Routers are used to connect different networks and route data between them. They forward data packets from one network to another, typically between local networks and the internet.
    Routing: Routers use IP addresses to make forwarding decisions and determine the best path for the data to reach its destination.
    Network Segmentation: Routers create separate broadcast domains, meaning they can divide networks into subnets to manage traffic more efficiently.
Switch
    Layer: Operates at the Data Link Layer (Layer 2), though some switches (Layer 3 switches) can perform routing functions as well.
    Function: Switches are used to connect devices within the same network (local area network, LAN). They forward data frames between devices on the same network based on MAC addresses.
    Switching: Switches use MAC addresses to determine which device on the network should receive the data. They create collision domains for each device connected to them, reducing network traffic collisions.
    Network Segmentation: Switches do not segment networks in the same way routers do. They only manage communication within a single broadcast domain (unless VLANs are used).


Key Differences
Feature	                                Router	                    Switch
OSI Layer	         Network Layer (Layer 3)	            Data Link Layer (Layer 2)
Function	    Connects different networks and 
                routes traffic between them	            Connects devices within the same network (LAN)
Addressing	    Uses IP addresses to route traffic	    Uses MAC addresses to forward frames
Traffic Control	Can segment networks into subnets and 
                    direct traffic between them	
                                            Manages traffic within a single network, reducing collisions
Network Segmentation	Yes (creates separate subnets)	    No (unless VLANs are configured)
Example	Home router connecting your local network 
                        to the internet	                
                                                    Office switch connecting computers in the same building


Routers connect different networks and route traffic between them using IP addresses.

Switches connect devices within the same network and forward data based on MAC addresses.

### What is the difference between TCP and UDP?
TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are two of the most important transport layer protocols in the internet protocol suite (TCP/IP). They are responsible for delivering data between devices over a network, such as the internet.
TCP:
    Transmission Control Protocol   
    Reliable, connection-oriented protocol
    Ensures that all data sent arrives in the right order and without errors.
    Establishes a connection before sending
    Sends data in order
    Resends lost packets    
    Web browsing, email, file transfer
UDP:
    User Datagram Protocol
    Connectionless, fast but unreliable protocol
    Sends data quickly without checking if it arrived
    No guarantee of delivery or order
    No connection setup
    No resending of lost packets
    Video streaming, Voice over IP(Zoom)

### What is a VPN?

A VPN (Virtual Private Network) is a technology that creates a secure, encrypted connection over the internet between your device and another network. It’s like a private tunnel through the public internet.
- Encrypts your internet traffic – so no one (not even your ISP) can see what you're doing online.
- Hides your IP address – your real location is hidden and replaced with the IP of the VPN server.
- Bypasses geo-restrictions – lets you access websites and services that might be blocked in your region.
- Adds privacy on public Wi-Fi – like in cafés, airports, etc., where your data is otherwise vulnerable.

1. You connect to a VPN server
2. The server forwards your requests to the internet, receives the response, and sends it back to you.
3. All communication is encrypted, so third parties can't snoop on your activity

### What is DNS?

Domain Name System
It translates human-friendly domain names (like google.com) into IP addresses (like 142.250.190.14) that computers use to find each other on the network.

Your computer asks the DNS server, The DNS server looks it up and replies, Your browser now knows where to go and connects to that IP

ping google.com

### What is DHCP?
Dynamic Host Configuration Protocol
a network protocol that automatically assigns IP addresses to devices (like your phone, laptop, or printer) when they connect to a network — so you don’t have to do it manually.

DHCP assigns:
    IP address
    Subnet mask
    Default gateway (az az IP-cím, amin keresztül a géped kilép az internetre vagy más hálózatba)
    DNS servers
    Lease time (how long the IP is valid)

Devices that act as DHCP servers:
    Routers (home or office)
    Windows or Linux servers
    Enterprise firewalls or network appliances


### What are some well-known ports?
    22: SSH (secure shell)
    80: HTTP web traffic
    3306 → MySQL
    5432 → PostgreSQL
    27017 → MongoDB
    DNS? 👉 53
    DHCP? 👉 67 and 68
    
### What are the private IP address ranges?
A privát IP-címek olyan címek, amelyeket belső hálózatokon (pl. otthoni Wi-Fi, irodai LAN) használunk. Ezeket nem lehet közvetlenül elérni az internetről, és nem is lehet őket publikus címként regisztrálni. RFC 1918 szabvány foglalja össze.

These are the 3 main blocks reserved for private networks, defined by RFC 1918:
ip-range                            cidr                    use
10.0.0.0 – 10.255.255.255       10.0.0.0/8          Large org networks
172.16.0.0 – 172.31.255.255      172.16.0.0/12      Mid-size networks
192.168.0.0 – 192.168.255.255   192.168.0.0/16      Home/Small biz routers

A CIDR (Classless Inter-Domain Routing) a hálózatok és IP-címek rugalmas osztályozását jelenti.
A /8, /12, /16 azt mutatja meg, hogy hány bitet foglal el a hálózati rész az IP-címből.
/8 = 255.0.0.0 → az első 8 bit a hálózaté → nagyon sok alhálózat vagy eszköz lehet
/16 = 255.255.0.0 → az első 16 bit hálózat, a többi host
/24 = 255.255.255.0 → nagyon gyakori otthoni használatnál

maszkolás: Ez határozza meg, hogy egy IP-cím melyik része a hálózat, és melyik a host (eszköz) része.

### How many usable addresses are in 192.168.1.0/24?

✅ Step-by-step:
192.168.1.0/24 means:
IP range: 192.168.1.0 – 192.168.1.255
The /24 means the first 24 bits are for the network, and the last 8 bits are for hosts.

🧮 Calculation:
8 bits for hosts → 2^8 = 256 total IPs
Subtract 2:
1 reserved for network address (192.168.1.0)
1 reserved for broadcast address (192.168.1.255)

✅ Usable addresses: 256 - 2 = 254
These are:
192.168.1.1 → 192.168.1.254

🧮 Hogyan lehet a maszk alapján számolni?
CIDR: pl. /24 → 32 - 24 = 8 bit a host részre
Ennyi bit → 2^8 = 256 cím, ebből:
1 a hálózati cím (.0)
1 a broadcast cím (.255)
254 használható IP marad hostoknak

🧪 Példa:
Maszk	         CIDR	    Használható IP-címek
255.255.255.0	    /24	    254 db
255.255.255.192	    /26	    62 db
255.255.255.224	    /27	    30 db
255.255.255.240	    /28	    14 db
### What network diagnostic/debugging tools are you familiar with?
- ping: Tests if a host is reachable.Measures round-trip time for packets    ping google.com
- nslookup / dig: Looks up DNS records
- ipconfig (Windows) / ifconfig / ip a (Linux/macOS):Shows IP configuration (addresses, gateways, etc.), Helps troubleshoot local IP issues.
- curl / wget	Test HTTP(S) endpoints, APIs, download files
- host	Quick DNS lookup (Linux/macOS)
- mtr	Combines ping + traceroute in real-time
### What is the purpose of the ARP protocol?
ARP stands for Address Resolution Protocol.
Its main job is to map IP addresses to MAC addresses within a local network (LAN).
When a device (like your computer) wants to communicate with another device on the same network, it knows the IP address, but to actually send an Ethernet frame, it needs the MAC address (hardware address).
That's where ARP comes in!

Let’s say your computer (IP: 192.168.1.10) wants to send data to the printer (IP: 192.168.1.20):
Your computer checks its ARP cache:
“Do I already know the MAC address for 192.168.1.20?”
If not, it sends an ARP request (broadcast):
“Who has 192.168.1.20? Tell 192.168.1.10!”
The printer responds with its MAC address.
Your computer stores that mapping in its ARP table, and now it can send Ethernet frames directly.

### What are the basic networking components in AWS?
Virtual Private Cloud (VPC)
    A VPC is a virtual network within AWS that simulates a traditional on-premise network.
    You can customize the IP address range, subnets, route tables, and security settings.
    A VPC allows you to define and control a virtual network that is isolated from other networks in AWS.
Subnets
    A Subnet is a range of IP addresses within a VPC.
    Subnets are used to segment the VPC into smaller networks.
    Public Subnet: A subnet that has a route to the internet.
    Private Subnet: A subnet that does not have a route to the internet but can connect to other subnets or services via NAT or VPN.
Internet Gateway (IGW)
    An Internet Gateway is a gateway that allows communication between instances in a VPC and the internet.
    It is used to enable internet access for resources in a public subnet.
Route Tables
    Route Tables define the rules that determine where network traffic is directed.
    Each subnet in a VPC is associated with a route table, which contains a set of routes.
    Example: Direct traffic to an internet gateway for internet access or to a virtual private gateway for VPN.
Security Groups
    Security Groups are virtual firewalls that control inbound and outbound traffic to individual instances (e.g., EC2).
    They are stateful, meaning if you allow inbound traffic, the return traffic is automatically allowed.
    Security groups control access to instances based on IP and port rules
Elastic IP (EIP)
    An Elastic IP is a static public IP address that can be associated with instances in your VPC.
    It allows you to remap an IP address to a different EC2 instance in the event of failure or maintenance.
NAT Gateway / NAT Instance
    NAT (Network Address Translation) allows instances in a private subnet to connect to the internet while keeping them private and hidden from the internet.
    NAT Gateway: A fully managed service by AWS, highly available and scalable.
    NAT Instance: A self-managed EC2 instance that performs the same function as a NAT gateway.


## Security
### What is encryption at rest and encryption in transit, and how are these implemented in AWS?
titkosítás nyugalmi állapotban és átvitel közben

at rest: 
    A nyugalmi állapotban történő titkosítás azt jelenti, hogy az adatokat akkor védjük, amikor azok egy tárolóeszközön (pl. merevlemezen, adatbázisban vagy fájlrendszerben) vannak elmentve. Ez megakadályozza, hogy az adatok olvashatók legyenek, ha valaki jogosulatlanul hozzáfér a fizikai tárolóhoz.
    - AWS: Amazon S3 (fájlok tárolása), Amazon RDS (relációs adatbázis)
    - titkosítási típusok: SSE-S3 – AWS automatikusan kezeli a kulcsokat. 
                            Kliensoldali titkosítás – Az adatokat te titkosítod, mielőtt feltöltöd az AWS-re.
    
    Encryption at rest protects data stored on disk (e.g., in databases, file systems, object storage) from unauthorized access. It ensures that even if the physical storage is accessed directly, the data is unreadable without the encryption key.

encryption at transit: 
    Ez a típus az adatokat akkor védi, amikor azok mozgásban vannak – például amikor az adatok egy kliens és egy szerver között közlekednek, vagy egyik AWS szolgáltatásból egy másikba kerülnek. A titkosítás célja, hogy az adatokat ne tudják lehallgatni vagy módosítani az átvitel során.
    - AWS: SSH – Biztonságos parancssori hozzáférés, 
                Amazon S3 – HTTPS kapcsolatok
                Amazon API Gateway: TLS encryption for APIs

    Encryption in transit protects data as it moves between systems—such as client to server or between AWS services—using encryption protocols (like TLS/SSL).

### Which service is responsible for monitoring and log collection in AWS?
Amazon CloudWatch: Collects and monitors metrics (e.g., CPU usage, memory, disk I/O)
                    Creates alarms based on thresholds
                    Visualizes data using dashboards

AWS CloudTrail: Tracks all API activity in your AWS account (Who did what, when, and from where)
                Logs AWS Management Console actions, AWS CLI calls
                Helps with security audits, troubleshooting
                real-time alerts



### What is a bastion host, and how can it be implemented in AWS?
a special-purpose instance that acts as a secure gateway to access private resources in a VPC (Virtual Private Cloud)—especially EC2 instances that don’t have public IPs.

A bastion host is a server that you expose to the internet to securely connect to your private network. Once connected, you can "hop" from the bastion to your internal servers
You don’t want your private EC2 instances exposed to the internet. So, you deploy a bastion host (with strict security settings), connect to it via SSH, and from there you can access your private EC2 instances.

implementation: 
1. Set Up a Public Subnet for the Bastion
Create a public subnet in your VPC.
Launch an EC2 instance (e.g., Amazon Linux or Ubuntu) with a public IP.
This instance becomes your bastion host.

2. Configure Security Groups
Bastion Host SG:
Inbound: Allow SSH (port 22) from your IP only.
Outbound: Allow SSH to private subnet instances.
Private EC2 SG:
Inbound: Allow SSH only from the bastion host’s private IP or its security group.

3. Connect to Private Instances via the Bastion
SSH into the bastion host first:
    ssh -i my-key.pem ec2-user@bastion-public-ip
Then SSH into a private instance from there:
    ssh -i my-key.pem ec2-user@private-instance-private-ip


### What are the key differences between security groups and NACLs?
both help control network traffic

Feature             | 🔒 Security Groups                    | 🌐 NACLs (Network ACLs)
Level of Operation | Instance-level (attached to EC2, etc.) | Subnet-level (controls traffic in/out of subnets)
Statefulness    | Stateful – return traffic is automatically allowed   | Stateless – rules must be defined for both directions
Applies To          | EC2, RDS, Lambda (within VPC), ENIs      | Entire subnet
Rule Direction      | Only allow rules                         | Both allow and deny rules
Rule Evaluation Order | All rules are evaluated together (implicit deny last) | Rules are evaluated in order (by rule number)
Default Behavior    | Deny all unless explicitly allowed        | Allow all unless modified
Number of Rules     | Limited (e.g., 60 inbound + 60 outbound)  | 20 per direction by default (can be increased)

How to Use Them Together
Security Groups: Think of them as firewalls on the EC2 level – they protect individual instances.
NACLs: Act like firewalls for the subnet, providing broader control.

🔁 Best Practice:
Use Security Groups for fine-grained, instance-level access control (e.g., allow SSH only from your IP).
Use NACLs to add an extra layer of defense at the subnet level (e.g., block known malicious IP ranges).

🎯 Quick Example
Let’s say you want to:
Allow HTTP (port 80) traffic to your EC2 instance from anywhere.
Block all traffic from a specific IP range.

You would:
Use a Security Group to allow HTTP inbound.
Use a NACL to deny traffic from the bad IP range.


### Which service is responsible for tracking activities on an AWS account?
AWS CloudTrail: logging and monitoring service
                Records all API calls and actions taken by users, roles, or AWS services.
                Provides a history of AWS account activity (who did what, when, from where, what resources affected)
                activities tracked: console logins, EC2 start/stop, s3 bucket access, IAM user and role changes
                data stored in JSON format


### Explain the difference between symmetric and asymmetric encryption!
symmetric:  one single key used, same for encrypt and decrypt, 
            If someone has the key, they can both lock and unlock the message
            fast speed
            Encrypting data at rest or in transit
            Must be shared secretly between parties
asymmetric: two keys: public and private 
            Public key to encrypt the data, private to decrypt
            slower
            used az SSH connections
            Public key can be openly shared, private key must be kept secret


### What is the Principle of Least Privilege, and how can it be implemented in AWS?
A Legkevesebb Jogosultság Elve
egy felhasználó, alkalmazás vagy rendszer csak a legminimálisabb jogosultságokkal rendelkezzen, amelyek szükségesek a feladatok elvégzéséhez. Ez csökkenti a biztonsági kockázatokat azáltal, hogy védi az adatokat a véletlen vagy szándékos károkozástól.

Use IAM Policies to Grant Minimal Permissions
    Define fine-grained permissions using IAM policies.
    Use AWS-managed policies only if they match your requirements

{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::example-bucket/*"
}

Use IAM Roles Instead of IAM Users
    Assign temporary, role-based access instead of creating long-term credentials.
    (Ideiglenes, szerepkör alapú hozzáférést adjunk)
    Example: Instead of hardcoding AWS access keys in an EC2 instance, assign it an IAM role with only necessary permissions.

Enable Multi-Factor Authentication (MFA)
    Require MFA for users with sensitive access (e.g., administrators)
    Enforce MFA through IAM policies:
    {
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {
        "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" }
    }
    }

### How do AWS IAM roles differ from IAM users, and in what scenarios would you use each?
IAM user: An IAM user represents a person or application that interacts directly with AWS. Each IAM user has its own set of permanent credentials (username and password or access keys) that are used to interact with AWS services.
    Permanent Credentials: IAM users have a unique set of credentials (passwords and access keys) that allow them to sign in to AWS services directly.
    Permissions: You assign policies directly to IAM users to control their access to AWS resources.

    When you need to create a unique identity for an individual person
    For interactive logins (e.g., accessing the AWS Management Console) or when a specific application needs access to AWS through API calls with permanent credentials.

IAM role: An IAM role is a set of permissions that define what actions can be performed on which resources, but it is not associated with a specific person or application. Instead, roles are meant to be assumed by trusted entities (such as an IAM user, an EC2 instance, or an AWS service).
    Temporary Credentials: IAM roles provide temporary security credentials that can be assumed by trusted entities. The credentials are automatically rotated and expire after a defined period.
    No Permanent Identity: Unlike IAM users, roles don’t have permanent credentials. Instead, they allow AWS resources or users to assume them when necessary.
    Assumed by Trusted Entities: An IAM role can be assumed by other IAM users, services (e.g., EC2 instances), or external entities (e.g., another AWS account).

    When you need to grant permissions temporarily or for a limited time (e.g., for AWS services like EC2 to interact with other AWS services).
    When an AWS service, instance, or function needs permissions to perform actions on behalf of a user or application.


### Explain the AWS Shared Responsibility Model in the context of security.
The AWS Shared Responsibility Model defines who is responsible for what when it comes to security in the cloud.It splits responsibilities between AWS (the cloud provider) and you (the customer).

AWS: protects the cloud infrastructure
You: protect everything you put in the cloud

1. AWS is responsible for "Security of the Cloud"
Physical data centers
Networking hardware
Storage and compute infrastructure
Database and availability zones

2. The Customer is responsible for "Security in the Cloud"
IAM users, roles, and access policies
Encryption (at rest/in transit)
Operating system (if managing EC2 instances)
Application code and data
Network configurations (e.g., Security Groups, NACLs)
Patching your own software and apps

AWS Megosztott Felelősségi Modell: Az AWS megosztott felelősségi modellje meghatározza, hogy ki miért felelős, ha az AWS-felhőben dolgozol.
A biztonságért való felelősség két részre oszlik: az AWS és te (az ügyfél) között.

1. AWS felelőssége: "A felhő BIZTONSÁGA"
Az AWS felelős a felhő alapjául szolgáló infrastruktúra biztonságáért, például:
Fizikai adatközpontok
Hálózati és tárolási infrastruktúra
Szerverek, adatbázisok, számítási kapacitás
Rendszerszoftverek, például a virtualizációs réteg (hypervisor)

2. Az ügyfél felelőssége: "A felhőn BELÜLI biztonság"
Te, mint ügyfél, felelsz mindazért, amit te hozol létre és konfigurálsz a felhőben:
Felhasználók és jogosultságok kezelése (IAM)
Titkosítás (adat átvitelkor és tároláskor)
Saját alkalmazások és azok biztonsága
EC2 példányok operációs rendszere és frissítése
Hálózati beállítások (pl. Security Group-ok, NACL-ek)
Naplózás, monitorozás (pl. CloudWatch, CloudTrail)

## Containers and container orchestration
A container orchestration (magyarul: konténerorchesztráció) olyan folyamat, amelynek célja a konténerek telepítésének, kezelésének, skálázásának és hálózatának automatizálása.
### What are the key differences between containers and virtual machines?
containers: shares host OS kernel, all container shares the same host OST
            fast, lightweight
            low resource usage, efficient and scalable
            Ideal for microservices & DevOps
            Managed by Docker, container runtimes; orchestrated via Kubernetes
VM: isolated OS per VM (saját op rdsz), each VM has its own guest OS
    slower, heavier (includes full OS for each VM)
    requires more disk splace, lower performance
    Good for running multiple OSs
    Managed by hypervisors like VMware, VirtualBox, Hyper-V


### What are the most important instructions in a Dockerfile?
A Dockerfile is a script with a set of instructions to build a Docker image. Some instructions are essential for almost every image, while others are more situational.

FROM: Base image – defines the starting point, always required (a konténer milyen operációs rendszerre vagy környezetre fog épülni)
RUN: execute a command (install packages), runs during build time
COPY: Copies files from your machine into the image (package.json)
WORKDIR: Sets the working directory inside the container
CMD: sets the default command that runs when container starts
EXPOSE: Declares which port the container will listen on
ENV: environment variables
ENTRYPOINT: nem felülírható parancs

# Alap image beállítása
FROM node:18
# Munkakönyvtár beállítása
WORKDIR /app
# Fájlok másolása és csomagok telepítése
COPY package*.json ./
RUN npm install
COPY . .
# Környezeti változó beállítása
ENV NODE_ENV=production
# Port dokumentálása
EXPOSE 3000
# Alapértelmezett parancs indításkor
CMD ["node", "index.js"]


### What is the difference between the CMD and the ENTRYPOINT instructions?
CMD: Running a default script or command, which can be replaced
    can be overwritten by passing arguments in docker run
    Provides default arguments to the container

FROM ubuntu
CMD ["echo", "Hello from CMD"]

docker run my-image
Hello from CMD

docker run my-image echo "Something else"
Something else



ENTRYPOINT: Running a fixed command 
            can not be overwritten (unless combined with CMD)
            Specifies the main executable of the container

FROM ubuntu
ENTRYPOINT ["echo", "Hello from ENTRYPOINT"]

docker run my-image
Hello from ENTRYPOINT

docker run my-image "additional text"
Hello from ENTRYPOINT additional text


### How does caching work in docker builds?
Amikor futtatod a docker build parancsot, a Docker lépésről lépésre építi fel az image-t. Minden egyes utasításhoz (FROM, RUN, COPY stb.) a Docker:
Ellenőrzi, hogy már építette-e meg ugyanazt az utasítást korábban.
Ha igen, és nem változott semmi, akkor újrahasználja a cache-t (előzőleg elmentett réteget).
Ha bármi változik, érvényteleníti a réteget és az összes következő lépést.

minden docker utasítás, újabb cache réteget hoz létre

Ha a package*.json fájlok nem változtak → a RUN npm install cache-elve marad.
Ha az alkalmazás forráskódja nem változott → a COPY . . cache-elve marad.
Ha bármi változik a COPY package*.json ./ fájlokban → a RUN npm install és minden utána lévő lépés újraépül.
Mivel a COPY . . utasítás gyakran változhat, az egész alatta lévő lépések újraépülnek

Mindig a legstabilabb és ritkábban változó utasításokat tedd felülre a Dockerfile-ban. Ez maximalizálja a cache használatát.
Ha a build során a --no-cache flag-et használod, nem lesz használva a cache

### What are some common practices for optimizing container image size?
- use minimal base image (alpine is smaller than ubuntu) FROM node:18-alpine
- avoids copying build tools and dev dependencies to the final image (COPY only what’s needed to the final image)
- Don’t copy everything — use .dockerignore (node_modules, tests, .git, README.md)

### What problems can occur when the "latest" tag is used? 
The latest tag doesn't actually mean the most recent version — it's just the default tag name if none is specified.
Docker may cache the latest image locally, and not pull updates unless forced with --pull.
If a new "latest" image breaks your app, and you didn’t track which version worked before, it’s difficult to revert.
If multiple developers are working on the same project using latest, they might all be using different versions of the base image
instead of latest: Use specific version tags
                    Document the tag in the Dockerfile
RUNTIME ERROR

### Explain the architecture of a Kubernetes cluster!
two main parts: 
Control Plane: 
    Responsible for managing the cluster and making global decisions like scheduling, monitoring, and responding to changes.
    Components of the Control Plane:
        kube-apiserver: front end
        etcd: key-value store for all cluster-data
        kube-scheduler: assigns pods to nodes
        kube-controller-manager: runs contollers

Worker nodes: 
    These run the actual application workloads (your containers in Pods).
    components: 
        kubelet: talks to the API server, ensures containers are running as expected
        lube-proxy: handles networking and routing
        container runtime: runs the containers

Pod: smallest deployable unit
    wraps one or more containers and shares their network and volume

A control plane irányítja a klasztert.
A worker node-ok futtatják az alkalmazásokat.
Minden kommunikáció az API szerveren keresztül történik.
Az etcd tárolja az állapotot.
A scheduler és controller manager gondoskodik az automatikus működésről és helyreállításról. 

➤ Control Plane (vezérlő sík):
Ha AWS-t használsz, és például az Amazon EKS-t (Elastic Kubernetes Service), akkor a control plane-t teljesen az AWS menedzseli — és ez nem fut a te VPC-den belül.

➤ Worker Node-ok:
A worker node-ok (EC2 gépek vagy Fargate konténerek) viszont a te VPC-dben futnak, amit te hozol létre vagy konfigurálsz.

### What is the Deployment Kubernetes object responsible for?
Deployment is a high-level object that is responsible for managing and maintaining the desired state of application Pods over time.
A Deployment automates the following:
    - Creates and Manages ReplicaSets: Ensures a specified number of Pod replicas are always running, If a Pod dies or a node goes down, Kubernetes automatically replaces it. Ensures high availability via replicas
    - Handles Rolling Updates: You can update the container image or configuration without downtime. Kubernetes rolls out changes gradually, replacing old Pods with new ones while keeping the app available.
    - Enables Rollbacks
    - Declarative Approach: You declare how many replicas, what image, and what configuration you want — and Kubernetes makes it happen.

apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-container
          image: my-image:v1




### What kind of probes are there in Kubernetes, and what are their use cases?
probes are used to check the health and readiness of your containers. There are three types of probes

Liveness Probe: 
    Purpose: Checks if the container is still alive.
    If it fails: Kubernetes restarts the container.

livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10

Readiness Probe: 
    Purpose: Checks if the container is ready to serve requests
    If it fails: Kubernetes removes the Pod from Service endpoints.

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 3
  periodSeconds: 5

Startup Probe: 
    Purpose: Checks if the application has started successfully.
    If it fails: Kubernetes kills and restarts the Pod.

startupProbe:
  httpGet:
    path: /start
    port: 8080
  failureThreshold: 30
  periodSeconds: 10

Kubernetes automatikusan futtatja a probe-okat, ha azokat megadod a Pod definíciójában (YAML-ben)
A kubelet, ami a node-on fut, hajtja végre ezeket a probe-okat, és visszajelzést küld a Control Plane-nek

### What is the difference between resource Limit and Request?
resource requests and resource limits are part of a Pod’s resource management strategy. They help the scheduler and the kubelet manage CPU and memory (RAM) effectively.

request (kérés): The minimum amount of CPU/memory guaranteed (minimum erőforrás, amit egy konténer kérhet)
        Used by the scheduler to place Pods on nodes
        If a node doesn’t have at least this much, Pod won’t be scheduled
        it just uses what's available
limit (korlát): The maximum amount a container is allowed to use (maximum, amit használhat)
         nodes	Used by the kubelet to enforce usage boundaries
         If the container tries to use more, it may be throttled or killed

resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"
    cpu: "500m"


### What is the Service Kubernetes object responsible for?
a special object used to expose and provide stable networking access to a set of Pods.
Even though Pods can come and go (e.g., after restarts or scaling), a Service gives them a reliable name and IP so that other applications or users can talk to them consistently.

Load balances traffic across the matching Pods.
Provides a stable IP and DNS name, even if the underlying Pods change.
Can expose your application internally in the cluster or externally to the internet

Types: 
    ClusterIP: Default. Exposes the service internally within the cluster only.
    NodePort: Exposes the service on each node’s IP at a static port
    LoadBalancer: Provisions an external load balancer
    ExternalName: Maps the service to an external DNS name.

Without a Service, you'd have to track Pod IPs manually, which isn't practical because Pods are ephemeral (they come and go).
With a Service:
You don’t need to worry about Pod restarts or rescheduling.
You get automatic load balancing and a stable access point.

A Service nem kapcsolja össze közvetlenül a Pod-okat vagy a konténereket. Inkább biztosítja, hogy a kívülről érkező kérések (pl. egy másik Pod vagy egy felhasználó) elérjék a Pod-okat egy stabil elérhetőségen keresztül.
A Service úgy működik, hogy a Pod-ok kiválasztására egy selector-t használ (például egy címkét app: my-app). Így a Service dynamikusan megtalálja a Pod-okat, és azok között osztja el a forgalmat.
A Service egy Kubernetes-en belüli külső és belső kommunikációt biztosít a Pod-ok között, de nem közvetlenül kapcsolja össze a konténereket. A konténerek egy Pod-ban működnek együtt és osztoznak a környezeti erőforrásokon

### What are the main differences between ConfigMaps and Secrets?
ConfigMaps:
    Used to store non-sensitive configuration data as key-value pairs
    They are typically used for configuration files, environment variables, or command-line arguments needed by applications.
    database URLs, API keys
    Data is stored in plain text format, it’s accessible in its original form

apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_URL: "http://mydb:5432"


Secrets:
    Used to store sensitive data, such as passwords, tokens, private keys, SSH keys or certificates.
    The main difference is that Secrets are designed to store data that must be kept confidential and should be protected from unauthorized access.
    Data is stored in Base64-encoded format (Base64 encoding is reversible, so the data is not truly encrypted)
    Can be encrypted at rest in Kubernetes (if configured), offering an added layer of security.
    Kubernetes also provides role-based access control (RBAC) policies to limit access to Secrets, ensuring that only authorized users or pods can access sensitive data.

apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
data:
  username: dXNlcjE=   # base64 encoded value for 'user1'
  password: cGFzc3dvcmQ= # base64 encoded value for 'password'


## Infrastructure as Code
### What is Infrastructure as Code? What are its advantages and disadvantages?
Infrastructure as Code (IaC) egy olyan módszertan, amely lehetővé teszi az IT infrastruktúra (mint például szerverek, hálózatok, tárolás stb.) kód és automatizálási eszközök segítségével történő kezelését és provisionálását, a manuális folyamatok vagy grafikus felhasználói felületek (GUI) helyett. Az infrastruktúra konfigurációját gép által olvasható fájlokban, általában deklaratív vagy imperatív formátumban írják le. Ezt követően az IaC eszközök (például Terraform, AWS CloudFormation, Ansible) futtatják ezeket a fájlokat, hogy létrehozzák, módosítsák vagy töröljék az infrastruktúra elemeit.
Az IaC révén az infrastruktúra úgy kezelhető, mint szoftver kód, amely lehetővé teszi a verziókezelést, az automatizált telepítést és a környezetek könnyű replikációját.

- Deklaratív: A végső állapotot határozzuk meg (például "3 EC2 példányra van szükségem meghatározott konfigurációval"), és az IaC eszközönek kell eldöntenie, hogyan érje el ezt az állapotot.
- Imperatív: Az infrastruktúra konfigurálásához szükséges parancsok sorozatát határozzuk meg (például "Hozz létre egy EC2 példányt, majd konfiguráld a biztonsági csoportokat, majd telepítsd a szoftvert").
- Verziókezelés: Az infrastruktúra konfigurációs fájljai kódként kezelhetők és tárolhatók verziókezelő rendszerekben (például Git), lehetővé téve a nyomon követést, az együttműködést és a visszaállítást.
- Automatizálás: Az IaC lehetővé teszi az infrastruktúra automatikus provisionálását, biztosítva a következetes és ismételhető környezeteket minimális manuális beavatkozással.

Mivel az infrastruktúra kódként van definiálva, ugyanaz a konfiguráció több alkalommal is alkalmazható különböző környezetekben

a manuális lépések eltűnnek, így jelentősen csökken a környezetek felállításának ideje.

Az infrastruktúra konfigurációi nyomon követhetők, verziózva és kezelhetők, mint bármely más szoftver kód, így könnyen visszaállíthatók, auditalhatók és kollaborálhatóak.

Terraform


### What are the basic commands of the terraform workflow?
terraform init
    Purpose: Initializes the working directory containing Terraform configuration files. It downloads the necessary provider plugins and sets up the backend configuration
    Usage: This command must be run first to set up the environment before you can apply any Terraform configurations.
terraform plan: 
    Purpose: Generates an execution plan, showing you what changes Terraform will make to the infrastructure based on the current state and configuration files. It helps you to review changes before applying them.
    Usage: This command doesn't actually make any changes but will provide a detailed report of what will be created, modified, or destroyed.
terraform apply: 
    Purpose: Applies the changes required to reach the desired state of the configuration as specified in the .tf files. This command will actually create, modify, or delete resources on the cloud provider.
    Usage: After running terraform plan and reviewing the output, you can apply the changes to your infrastructure.
terraform destroy: 
    Purpose: Destroys all the resources managed by the Terraform configuration in the current working directory. This is useful when you want to clean up all resources created by Terraform.
    Usage: It will prompt for confirmation before actually destroying the resources.
terraform output: 
    Purpose: Retrieves the output values defined in the Terraform configuration after applying the changes. Output values are used to share data between Terraform configurations or for post-deployment actions.
    Usage: This command allows you to view specific outputs defined in the configuration.
terraform state: 
    Purpose: Provides various subcommands for managing the Terraform state file, which tracks the current state of resources managed by Terraform. You can use it to inspect, modify, or migrate state information.
    Usage: Useful for advanced users or situations where manual state management is required.


### What is the difference between resources and data sources in terraform?
Resources: 
    Purpose: Resources are the components that Terraform manages. They represent the infrastructure objects (such as virtual machines, networks, or storage) that Terraform creates, updates, and deletes.
    Lifecycle: Terraform is responsible for the lifecycle of a resource, meaning it will create, update, or destroy the resource based on the configuration.
    Example: If you want to create an AWS EC2 instance or an S3 bucket, you define a resource for it in Terraform.

resource "aws_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}

Data Sources: 
    Purpose: Data sources allow you to fetch information from the infrastructure that already exists, whether it's managed by Terraform or created outside of it. This data is read-only and cannot be modified by Terraform.
    Lifecycle: Unlike resources, data sources are used to retrieve information about existing resources, not create or modify them. They do not have a lifecycle in terms of creation and destruction, as they only read the current state of the infrastructure.
    It does not change the infrastructure, only retrieves data.
    Example: If you want to get information about an existing AWS EC2 instance, subnet, or security group (without managing them), you would use a data source to retrieve that information. ex: when You want to retrieve the latest Amazon Machine Image (AMI) ID to use for the EC2 instance.

data "aws_ami" "latest" {
  most_recent = true
  owners      = ["self"]
}


### What does state mean in the context of terraform?
Terraform által kezelt infrastruktúra aktuális konfigurációját jelenti. Ez egy rekord, amely tartalmazza az összes erőforrás aktuális állapotát, amelyeket a Terraform kezel. Az állapot segít a Terraformnak abban, hogy tudja, mely erőforrások léteznek, milyen beállításokkal, és hogy milyen változtatások szükségesek, ha a konfigurációt alkalmazzuk.

State File (terraform.tfstate):
    The state is stored in a state file (typically named terraform.tfstate).
    This file is automatically updated when you run commands like terraform apply and it stores the current values of all resources managed by Terraform.
    It is important to keep the state file safe and secure, as it contains sensitive information about the infrastructure.
    When you run terraform plan, Terraform compares the current state (from the terraform.tfstate file) with the desired state (from your configuration files). It uses this comparison to generate an execution plan.
    When you run terraform apply, Terraform updates the infrastructure to match the desired state, and then updates the state file accordingly.

Terraform provides commands to manage the state, including:
    terraform state list: Lists the resources in the current state.
    terraform state show: Shows detailed information about a specific resource in the state.
    terraform state rm: Removes a resource from the state file without deleting it.
    terraform state mv: Moves a resource to a new location in the state file.

### What are modules in terraform?
In Terraform, modules are containers for multiple resources that are used together

Root Modul:
    A root modul az alapindulási pontja minden Terraform konfigurációnak. Ez az a mappa, amely tartalmazza az .tf fájlokat, és ahol a Terraform parancsokat futtatod.

Local module – saját modul, amit te hozol létre
module "example" {
  source = "./modules/example"
  variable1 = "value1"
  variable2 = "value2"
}

Remote module – pl. Terraform Registry-ből:
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"
  name    = "my-vpc"
  cidr    = "10.0.0.0/16"
}

A modul általában a következő fájlokat tartalmazza:
    main.tf: Erőforrásokat és egyéb Terraform kódot definiál.
    variables.tf: A modul bemeneti változóit definiálja.
    outputs.tf: A modul kimeneti értékeit definiálja.
    terraform.tfvars: (Opcionális) A változók értékeinek megadása, különösen a nem alapértelmezett értékekhez.

Ha csak egy fájl van egy modulban, akkor azt is egy mappába kell tenni, és a modult úgy kell hivatkozni, hogy:
source = "./modules/simple_ec2"

### List the meta-arguments in terraform with their use cases!
In Terraform, meta-arguments are special arguments that can be used to control the behavior of resources, modules, and other constructs. These meta-arguments are not specific to the resource or module type but provide additional configuration options or modify the behavior of the infrastructure code.

count: 
    Use Case: The count meta-argument allows you to create multiple instances of a resource, module, or data source. It's typically used when you want to replicate a resource a specific number of times.

resource "aws_instance" "example" {
  count = 3
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}

for_each: 
    Use Case: for_each allows you to create multiple instances based on a set or map. It’s more flexible than count and can be used when you want to iterate over a collection of values and create a resource or module for each item in the collection.

resource "aws_security_group" "example" {
  for_each = toset(["sg-12345678", "sg-87654321"])
  name     = "example-sg-${each.value}"
  vpc_id   = "vpc-12345678"
}
This will create security groups based on the items in the set.

depends_on: 
    Use Case: depends_on explicitly sets dependencies between resources. It's used when Terraform can't automatically determine the correct order of resource creation, ensuring that one resource is created before another.

resource "aws_s3_bucket" "example" {
  bucket = "my-bucket"
}

resource "aws_s3_bucket_object" "example_object" {
  depends_on = [aws_s3_bucket.example]
  bucket     = aws_s3_bucket.example.bucket
  key        = "object.txt"
  content    = "Hello, World!"
}
This ensures that the aws_s3_bucket_object is only created after the aws_s3_bucket is created.

lifecycle: 
    Use Case: The lifecycle meta-argument controls how Terraform handles resource updates, deletions, and other changes. You can use it to specify behaviors like ignoring changes to specific attributes or preventing resource destruction.

resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"

  lifecycle {
    prevent_destroy = true
  }
}

provider: 
    Use Case: The provider meta-argument is used to associate a resource or module with a specific provider configuration. You may have multiple provider configurations (e.g., for different regions) and need to specify which one to use for a particular resource.

resource "aws_instance" "example" {
  provider = aws.us_east_1
  ami      = "ami-12345678"
  instance_type = "t2.micro"
}

provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}

output: 
    Use Case: The output meta-argument defines values to be exported from your Terraform configuration. This allows you to view or use the output values of your resources, modules, or data sources after the Terraform plan is applied.

output "instance_id" {
  value = aws_instance.example.id
}

validate: 
    Use Case: The validate meta-argument is used in the context of the terraform validate command to check the configuration for syntax errors or issues before applying changes.

ignore_changes: 
    Use Case: ignore_changes is used within the lifecycle block to specify resource attributes that Terraform should ignore when performing plan or apply operations. This is useful when you want to retain manual changes to a resource but prevent Terraform from overriding those changes.

module: 
    Use Case: The module meta-argument allows you to reference and configure a module. It’s used when invoking a module inside your Terraform configuration.


### What is the best practice for a terraform project's file structure?

1. Root Directory
    The root directory of your Terraform project should contain the overall structure of the project, including common files like terraform.tfvars, main.tf, and provider.tf. It’s important to keep the root directory organized and clean

terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── provider.tf
├── backend.tf
├── modules/
└── environment/

2. File Descriptions: 
    main.tf: Contains the main configuration for your Terraform resources, such as EC2 instances, VPCs, or S3 buckets. This file will often reference or call the modules that implement reusable infrastructure components.

    variables.tf: Defines input variables used across your Terraform configurations, such as instance types, region, or any configurable values. It’s where you declare variable types, default values, and descriptions.

    outputs.tf: Contains output values that are returned after Terraform has successfully created or modified infrastructure. For example, instance IDs, public IPs, etc.

    terraform.tfvars: Contains the actual values for the variables declared in variables.tf. This file is typically not committed to version control and is often ignored using .gitignore.

    provider.tf: Specifies the provider configurations, such as AWS, Azure, GCP, etc., including authentication credentials and region information. You can also specify provider aliases here.

    backend.tf: Contains backend configuration settings to define how Terraform stores its state. This is critical for ensuring consistent state management in team environments and could include configurations for remote backends (e.g., S3, Azure Blob Storage).

3. Modules Directory
Modules are reusable and independent Terraform configurations that encapsulate a specific piece of your infrastructure. It’s best practice to create modules for components like networking (VPC), compute instances (EC2), and databases (RDS) to make your infrastructure modular and reusable.

modules/
├── vpc/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── README.md
├── ec2/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── README.md

4. Environment Directory
If your Terraform code is managing multiple environments (e.g., dev, staging, production), you can organize your configurations into separate directories for each environment.

environment/
├── dev/
│   ├── main.tf
│   ├── variables.tf
│   ├── terraform.tfvars
│   └── outputs.tf
├── staging/
│   ├── main.tf
│   ├── variables.tf
│   ├── terraform.tfvars
│   └── outputs.tf
└── production/
    ├── main.tf
    ├── variables.tf
    ├── terraform.tfvars
    └── outputs.tf

5. Version Control and .gitignore
Always include a .gitignore file to prevent sensitive data from being committed to version control
*.tfstate
*.tfstate.*
.terraform/
terraform.tfvars



### POD + Kontainer: 
A Pod a Kubernetes-ben egy vagy több konténert tartalmaz.
A Pod-ban található konténerek egy közös hálózati névvel és közös tárolókkal osztoznak.
Ha több konténer van egy Pod-ban, akkor ezek a konténerek megosztják a környezetet, és könnyen kommunikálhatnak egymással.
Konténerek a Pod-ban együtt futnak és ugyanazt a helyi IP-t használják.
A konténerek ugyanazt a hálózati környezetet és a shared storage-ot használják.
Mivel egy Pod-ban futnak, mindkét konténer ugyanazt a localhost IP-t használja, így egy konténer közvetlenül elérheti a másikat a localhost címzéssel.
A konténerek egy hálózati stack-et osztanak meg, így könnyen kommunikálnak egymással, például egy HTTP kérésen keresztül, ha webalkalmazásról van szó.