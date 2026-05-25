# Port Scanner
A Python-based TCP port scanner built to identify open ports on a target host.
## What It Does
- Accepts a target IP address or hostname as user input
- Scans ports 1 through 1024 (well-known ports)
- Reports any open ports found
- Uses a 1-second timeout per port to avoid hanging on filtered ports
## How To Run
1. Make sure Python is installed
2. Run the script: 'python scanner.py'
3. Enter a target IP or hostname when prompted
## Example Output
Scanning 127.0.0.1...
Port 135 is OPEN
Port 445 is OPEN
## Security Note
This tool is for educational purposes and authorized testing only.
Do not scan systems you do not own or have explicit permission to test.
## Skills Demonstrated
- Python socket programming
- Network reconnaissance concepts
- TCP connection handling