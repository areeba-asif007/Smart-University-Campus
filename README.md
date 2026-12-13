# Smart-University-Campus
Smart University Campus Network & Cyber NOC Web Portal

1. Project Overview

The Smart University Campus Network is a secure, segmented enterprise network designed and simulated in Cisco Packet Tracer, integrated with a custom-built Cyber NOC (Network Operations Center) Web Portal hosted on a Data Center server. The architecture divides the campus into three distinct security zones based on departmental needs, ensuring high availability for students while enforcing strict Zero-Trust security for administrative records.

2. Key Features & Architecture


A. Three-Zone Network Segmentation

1. IT Department Zone (Dynamic Student Zone):
	• Configured with DHCP so new student PCs and devices automatically receive IP addresses without manual setup.
	• Protected using Extended Access Control Lists (ACLs) to block unauthorized access to the Admin Office network while permitting normal internet and campus services.
2. Central Library Zone (Dynamic Student Zone):
	• Uses DHCP configuration to seamlessly connect daily visiting students and library systems.
	• Isolated from sensitive administrative servers via Extended ACLs, ensuring no library user can access confidential admin data.
3. Admin Office Zone (Zero-Trust Restricted Zone):
	• Contains confidential university records and sensitive management systems.
	• Configured strictly with Static IP addresses for authorized PCs only; no unauthorized or extra devices can connect dynamically.

B. Advanced Network Security

• Extended ACL Traffic Filtering: Strictly blocks all traffic originating from the IT Department and Central Library toward the Admin Office network.
• Port Security & Automatic Port Blocking: Enabled on Admin Office switches to bind authorized MAC addresses. If an unauthorized person plugs an unknown PC into an admin switch port, Port Security immediately detects the unknown MAC address, shuts down the port (err-disabled), and triggers a live security alert on the NOC dashboard.
• Firewall & Routing: Implemented core routing and firewall policies to manage inter-VLAN/inter-departmental traffic securely.

C. Cyber NOC Web Portal (Monitoring & Control)

Hosted directly on the Data Center Server, the Cyber NOC web dashboard provides centralized monitoring and role-based access control:
• Student Login (Read-Only Access): Allows students to view basic network status and campus announcements without modifying any settings.
• Admin Login (Full Control Access): Grants administrators full privileges to manage IP allocations, inspect live firewall and ACL policies, and monitor real-time port security alerts.

3. Installation & Setup Guide


Prerequisites

• Cisco Packet Tracer (Version 8.0 or higher recommended)
• A modern web browser (built into Cisco Packet Tracer PCs)

Step-by-Step Setup Instructions

1. Download the Project:
	• Click the green <> Code button at the top of this repository and select Download ZIP, or clone the repository using:bash
git clone https://github.com
Use code with caution.
2. Extract Files:
	• Unzip the downloaded folder on your computer.
3. Open in Cisco Packet Tracer:
	• Launch Cisco Packet Tracer.
	• Go to File > Open and select the .pkt project file from the extracted folder.
	• Wait 30–60 seconds for all switches, routers, and DHCP services to converge (all link lights turn green).
4. Verify DHCP & ACL Security:
	• Open any PC in the IT Department or Central Library, go to Desktop > IP Configuration, and verify that an IP address is assigned automatically via DHCP.
	• Test connectivity by pinging an Admin Office PC; the request will be blocked by the Extended ACL.
5. Test Port Security (Optional):
	• Connect a new PC to an unused port on the Admin Switch. The port will automatically shut down upon detecting an unauthorized MAC address.
6. Access the Cyber NOC Web Portal:
	• Open any authorized PC, go to Desktop > Web Browser, and enter the Data Center Server IP address.
	• Log in using either Student credentials (for read-only view) or Admin credentials (for full IP management, firewall policy inspection, and live alerts).

4. Technologies & Protocols Used

• Simulation Tool: Cisco Packet Tracer
• Routing & Switching: Inter-VLAN Routing, Static/Dynamic Routing, Layer-2 Switching
• Services & Security: DHCP Server, Static IP Addressing, Extended ACLs, Switch Port Security (MAC Sticky/Violation Shutdown), ASA Firewall
• Web Portal: HTML/Web Server hosted on Cisco Packet Tracer Data Center Server

5. Author & Submission Details

• Name: Areeba Asif
• Registration No: INFT-251101045
• Department: BS Information Technology (3rd Semester)
• University: Khwaja Fareed University of Engineering & Information Technology (KFUEIT)
• Course: Computer Networks (Final Semester Project)
• Submitted To: Sir Huzaifa Maqbool
Digital Signature:
Areeba Asif
INFT-251101045
