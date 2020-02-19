# Lab 1-3

## The Harvester
### Purpose
Automatically gathers OSINT information about a given target after being provided a company or domain name.
### Usage and arguments
Within Kali the script can be called from anywhere in the terminal under the name theHarvester
* -d : Specifies the domain that The Harvester should query
* -l : Specifies the number of search results that will be displayed
* -b : Let's you change the source to be searched. options like linkedin, google, trello, and twitter can all be useful options.

## Netcraft Site Report
### Purpose
Automatically gathers information about a given website and provides a clean, easy to read report. Provides whois information, their IP allocation, hosting history, technologies the site is using, etc.
### Usage
To use, go to [sitereport.netcraft.com](sitereport.netcraft.com) and enter the url that you want to have a report generated for. The information will be automatically collected and gathered for you.

## Metagoofil
### Purpose
Automatically searches and downloads files available on a given target domain using google dorking techniques.
### Usage and Arguments
To use in Kali first it must be installed with `apt-get install metagoofil`. It will then be available in the terminal under the name metagoofil.
* -d : Specify the domain to target
* -e : Specify the delay in seconds between searches. Google may block searches if run too quickly. 10 seconds worked for my purposes.
* -l : How many results to search, default 100, often should be lowered
* -o : Directory to save any found files
* -t : File types to download. A list of file types can be entered in format 'pdf, doc, xls, ppt, docx, xlsx'

# Lab 2-2

## NMAP
### Purpose
NMAP is a flexible, adaptable tool that provides a variety of functions. At it's most basic level, however, it is the industry standard port scanner, able to use a variety of techniques to determine which ports on any given device may be open or closed. It is also capable of performing basic vulnerability scanning and OS printing.

### Basic Usage and Arguments
The command is called from the command line in the following format `nmap [scan arguments] [ip address range] [output arguments]`

**Input Arguments**
* -sS : Syn Scan, the default NMAP port scan. Sends just a syn scan to each port.
* -sT : Full TCP handshake scan. Matches open ports with high confidence but is very visible.
* -sN / sF / sX : Null, Fin, and XMAS scans. May avoid firewall rules and attempt to identify ports by sending strange packets that trigger specific replies if the standard TCP implementation is followed. Do not work well on Microsoft systems.
* -p : Specify which ports you want to be scanned in format 80, 443, 21, 22
* -sV : Attempts Service Identification on open ports. Useful when strange port numbers are encountered or you believe non-standard ports may be used.
* -T : Timing argument. Takes a number from 0-5 with higher being faster. Generally once inside a network fast scans can be used.
* -Pn : Skip host discovery. This flag should always be used, otherwise some hosts can be skipped that are online.
* -iL : Allows for targets to be read from an input file. File must be formatted with each ip address or hostname to be scanned separated by a space, tab, or newline. 
* -O : Allows for OS Scan Detection to be performed. If being run, the flags `--osscan-limit` and `--max-os-tries 2` should be set to prevent NMAP from wasting time attempting to fingerprint PCs it will have trouble successfully identifying. 

**Output Arguments**
* -oN / -oX / -oG : Output NMAP results to a file in normal, XML, or Greppable format.

### Troubleshooting
While running this lab I had an early problem where I was unable to detect all of the devices that should have been visible on the network. This was because I was failing to use the -Pn flag and host discovery was skipping an online device. Making sure to include that flag with every NMAP scan is fairly important.

# LAB 3-1
## NMAP NSE

### Basic Usage and Arguments
Using the NMAP NSE (NMAP Scripting Engine) allows you to perform additional tasks with NMAP. This can include some basic vulnerability    

To use the default scripts that come with nmap, the `--script` argument should be used. This argument accepts either a script category, script name, or a directory path to a directory containing scripts. In addition, the `-sC` flag could be passed to run the "default" scripts

### Useful Script Categories
* auth - Contains scripts that try to guess or obtain credentials
* brute - Attempts to bruteforce systems
* dos - Attempts to perform denial of service attacks on certain ports/services
* exploit - Checks to see if exploits exist by performing exploits
* fuzzer - Likely should not be run, sends random input to services to see if any bugs may occur. Bandwidth and processor intensive
* vuln - Contains scripts that try to perform basic vulnerability scans. 

### Issues and Troubleshooting
I had an issue where running scripts in the vulnerability category would cause NMAP to hang at 98.57% completion for long periods of time. Because of this I was unable to use this category. Troubleshooting steps would be to check to see which scripts are in that category, and run them one by one.

# LAB 4-1/2/3
## Nessus

### Basic Usage and Arguments
Nessus is a vulnerability scanning tool that can be used to help discover vulnerabilities on a system. It has hundreds of vulnerability tests (called plugins) that it can run against a target system, and will automatically generate a list of all found vulnerabilities on a given set of systems. 

### Installation
To install the free home version that allows you to scan a limited number of hosts, you can simply go to tenable's website, download the installer, and register for an activation code. Once everything is installed, you control Nessus through your web browser on port 8834 by default.

### Creating and running a scan
1. Go to Policies -> New -> Advanced Scan
2. Name the scan
3. (Optional) provide credentials in the credentials tab to perform a local security check. 
4. Set any discovery settings in the discovery tab here.
5. Leave Assessment default
6. Disable any plugins you do not want to use.
7. Save the policy
8. Go to scans, select your newly created scan as the template
9. Select the network to taret
10. Name the scan
11. Launch