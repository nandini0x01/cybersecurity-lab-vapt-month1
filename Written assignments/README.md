Cybersecurity Lab

I built a VAPT lab using Kali Linux on VMware Workstation Pro. A virtual machine let me change configurations and run security tests in a contained environment, with snapshots as recovery points.

To harden the system, I configured UFW to deny incoming connections and allow outgoing ones. I created a standard user, labuser, and confirmed it could not run sudo, following the principle of least privilege. I also disabled the smartmontools service to reduce unnecessary services.

For testing, I scanned the local machine with Nmap. The default scan of 1,000 TCP ports found nothing open, but a full-port scan found port 1716. Using ss, I traced it to kdeconnectd. This taught me that a limited scan can miss listening services, and that an open port should be investigated before deciding whether it is a risk.

One limitation is that I scanned only 127.0.0.1. This shows what is listening locally but does not test how the firewall handles traffic from another machine. As a next step, I would scan the Kali VM from a second VM on an isolated network, and disable KDE Connect if it is not required.

Overall, the project helped me understand hardening, verification and evidence collection, and why each security claim should be supported by command output.
