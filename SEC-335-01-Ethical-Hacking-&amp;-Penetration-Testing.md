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

# LAB 3-2
## OPEN-VAS

### Basic Usage and Arguments
Open-VAS is an open source vulnerability scanner built on top of Nessus 2's vulnerability scanning framework. It is still used today, and is a good choice for smaller networks due to the wide range of vulnerability scanning options and non-existent cost to purchase. 

### Setup
With openvas installed, you may start it with `openvas-start`
You will want to verify that the openvasd, openvasmd, and gsad services are running using `netstat -nltp`
Note the gsad port, and connect to the Open-VAS web interface in your browser at `https://127.0.0.1:[gsad_port]`

### Creating and Running a Scan
1. Create target entries for each target in Configuration > Targets
2. Create a new task, selecting your target and scan config (Full and Fast is a good choice)
3. Save and Run

### Viewing and Exporting Scan Report
1. Click on the name of the task created. This will bring you to the task details page.
2. Under the reports heading, click the date link. This will link you to the report of the vulnerabilities. 
3. If export desired, select a file type from the drop-down in the Report: Results bar, and click "Done"
4. On following screen click the download arrow next to the desired report, and choose to save the file when the dialog option appears.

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
9. Select the network to target
10. Name the scan
11. Launch

# LAB 5-1

## CEWL

### Basic Usage and Arguments
CEWL (pronounced cool) is a tool that generates lists of words based on a web page. This is useful when performing password guessing attacks, as you can generate lists of words that appear in a target's biography, linkedin, personal site, etc. Uses spidering techniques to follow links present on target URL to gain as much info as possible. This outputs a file with your words in it, one per line as they appeared in the web page.

Call with the command `cewl [options] target_url`

* -d: Determines the depth that their web crawler is allowed to search to (how many links deep it can go.) Default 3
* -o: Let's the spider visit sites outside of the target URL
* -w: Outputs the results of the command to a file
* --with-numbers: Allows words to contain numbers
* -a: Include page metadata in the word list.
* -e: Include email addresses in the word list.

### Troubleshooting
* If not information or no words are provided, it may be due to the dynamic content hosted on the page. CEWL struggles to pull words from some modern web pages like LinkedIn
* CEWL can only work with web pages that are being hosted online. If you want to pull words from a local web page, you'll have to run your own web server and point CEWL at the page you're hosting. 

## RSMANGLER

### Basic Usage and Arguments
RsMangler is a tool that mangles a list of words using several possible techniques. This is very useful when performing a password guessing attack as it dramatically inflates your list with potential passwords to guess by including common substitutions, additions, etc. that people may add to their base word. Outputs a list of new, mangled words, one per line.

Can be used at it's most basic by using the command `rsmangler --file [input file] -o [output file]`

Arguments actually turn the listed mangle off, rather than turning it on. Full list of mangles not provided here because they are very long.
* -x: Lets you set the maximum word length
* -m: Lets you set the minimum word length
* -T: Disables full 1337 5p33k mangle. Useful as this expands your password list by a ton.

## NCRACK

### Basic Usage and Arguments
A tool that takes as input a list of potential passwords, a list of usernames, and a target IP and Service combination. Attempts every possible combination of usernames and passwords and prints any successful combinations to screen, or optionally to file. Contains modules to break ssh, rdp, ftp, Telnet, HTTP(s), WordPress, Pop3(s), IMAP, CVS, SMB, etc.

Can be used at it's most basic with the command `ncrack --user [target username] -P [password list file] [targetip]:[port]`
The service being attack is selected automatically based on port number if ncrack is used this way.
* -iX allows for target input from NMAP's XML output format.
* -p: Allows a list of services to be passed to target
* -P: Argument to specify list of passwords
* -U: Argument to specify list of users.
* -T: Timing template. Takes value 0-5 with 5 being fastest.
* oN/-oX: Takes filename as arg, outputs to normal or XML format.
* -f: Quits cracking after first credential is found. 

# LAB 6-1/2

## Metasploit

### Description
Metasploit is a framework that can be used to develop and exploit proof of concepts. It comes packaged with a wide variety of tools to allow you to test for exploits on a system, deliver payloads once the system has been exploited, and to interact with systems. 

### Setup
In Kali Linux metasploit is already installed, though it does not come started by default. To start metasploit on Kali, the following steps must be taken.

1. start PostgreSQL database with `sudo service postgresql start`
2. Start the msf database with `sudo msfdb init`
3. Launch the metasploit console with `msfconsole`

### Commands
* workspace -a: Create a new workspace and set it as your current working workspace
* workspace: Switch to a new workspace
* search: Allows you to search for a metasploit module. search MySQL searches for any module related to MySQL for example
* use: Allows you to set which metasploit module you want to use
* info: Allows you to view the options for a given module
* set: Allows you to set the values for the module you are currently using.
* exploit: Launch the module you are currently using.
* sessions: Allows you to view a list of open sessions nmap is tracking. To interact with a session, enter the command `sessions [session_id]`
* nmap_db: Accepts arguments just like NMAP. Allows you to populate your service and host databases using NMAP.
* services: Allows you to view a list of all known services
* hosts: Allows you to view a list of all known hosts

### Refining Searches
To refine searches, you may search in specific categories. Particularly useful ones include:
* category: search for particular categories of exploit
* CVE: Searches for exploits related to a particular CVE ID
* description: searches for text in the description of the exploit.

Example: `search description:"SMB Version" category:auxiliary` will return only auxiliary modules with the the string "SMB Version" in the description.

### Troubleshooting
* If you attempt to use the exploit command and receive a notice that the command was not found, you need to make sure you are using a module first.
* If `set PAYLOAD [path to payload]` is not working, it may be that there is a default payload already set for the module.
* Some shell exploits do not provide a prompt. If you believe your shell should be working, try entering a command.

# LAB 7-1

## Shellshock via Apache CGI

### Description
This is a technique rather than a software. Systems running versions of Bash that are vulnerable to shellshock as well as Apache CGIs are vulnerable to a critical remote code execution attack.  

### Setup
I setup two VMs, one running KALI 2019.4, the other running a simple Apache CGI page that printed out the current system date time.

### Exploit.
From the Kali system, I made a request to the server where my user agent contained a shellshock command to print the /etc/passwd file. Since the user agent is stored off as a variable, when the subshell is created to respond to my request the embedded command will run. `wget -U "(){ test;};echo \"Content-type: text/plain"; echo; echo; /bin/cat /etc/passwd`

When this request is received by the webserver, the page created by the response will also include a full printout of the password file. 

# LAB 9-1

## John the Ripper

### Description
John the Ripper, aka John or JTR is the standard software used for password cracking. It provides the tools needed to recombine an /etc/passwd and an /etc/shadow file, and then attempt to crack the passwords stored in the combined file. 

### Basic Usage and Arguments
There are two steps involved in the basic cracking process. First, the /etc/passwd and /etc/shadow files need to be recombined. To do this, the command `unshadow [passwdfile] [shadowfile] > [combinedfile]` can be used, where each of the variables in brackets is the path where that file can be found or saved.

Then, the command is simply `john [combinedfile]`.

If the user would like to use a passwordlist other than the default, or would like to impliment mangling rules, the following flags can be used.
* --wordlist=[pathtowordlist] - Allows the user to specify a particular wordlist.
* --rules - Enables mangling rules. 

# LAB 10-1
## PHP Shell Lab

### Description
This lab covered the process of creating a basic PHP web shell and interacting with it to run commands on your target server through your web connection.

### Setup
In order to create a PHP web shell you have to have a means to create or upload a PHP file on the target system. That can be accomplished in a number of ways.
1. Using a file upload tool provided by the web-server to upload the file
2. Use another exploit or low level access to create the file on the server.
3. Use another web exploit such as XSS to create the shell.

A simple PHP GET webshell can look a little something like this.
`<?php system($_GET['cmd']; ?>`

### Usage
In order to interact with the above script, you would send a webrequest that looks like the following.
`http://127.0.0.1/cmd.php?cmd='cat%20/etc/passwd'`

More complex webshells may use obfuscation techniques within the code to make it less obvious what command is being run, or may use several layers of encoding on the commands to make them less likely to be read by an IDS.