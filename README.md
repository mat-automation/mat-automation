Hi 👋, I'm Mat (Mathias) Lemke

A tech enthusiast with about 2x decades of experience focused on GNU/Linux, virtualisation, storage and backup solutions.

Storage Engineer, Storage Admin. I work mainly with Linux as well as w/ NetApp & DELL-EMC PowerScale.

🌱 I’m currently learning to become an **DevOps Engineer** specialiast for Storage Systems

Also I'm an open source enthusiast #Arch #Linux 🐧

<p align="left"> <img src="https://komarev.com/ghpvc/?username=mat-automation&label=Profile%20views&color=0e75b6&style=flat" alt="mat-automation" /> </p>

<h3 align="left">Connect with me:</h3>
<p align="left">
<a href="https://linkedin.com/in/mat-lemke-b156a121" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="mat-lemke-b156a121" height="30" width="40" /></a>
</p>

<h3 align="left">Languages and Tools:</h3>
<p align="left"> <a href="https://www.gnu.org/software/bash/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/gnu_bash/gnu_bash-icon.svg" alt="bash" width="40" height="40"/> </a> <a href="https://www.docker.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="docker" width="40" height="40"/> </a> <a href="https://kubernetes.io" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/kubernetes/kubernetes-icon.svg" alt="kubernetes" width="40" height="40"/> </a> <a href="https://www.linux.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="linux" width="40" height="40"/> </a> </p>



## Things I've Built

I'm in love with my HomeLab because there is always something exciting and new to learn.

At the core of my HomeLab runs Proxmox VE and Docker (LXC Container) nowadays to serve several basic IT needs.

3-node HA /ceph Cluster:
- 2x Minisforum MS-01, PVE (Intel i5 and i9, each 48GB RAM)
- 1x HUNSN RJ42, PVE (Intel N100, 32GB RAM)

2x single node PVE nested Proxmox Backup Server:
- 1x HUNSN RJ03, daily, 14d max (Intel N5105, 32GB RAM)
- 1x DELL T320, runs weekly & daily merged (Intel Xeon, 96GB RAM)

1x single node Pi5 for K3s Homelab.

Storages:
- Main> QNAP TVS-951X 3x 18TB EXOS
- Bck> DSM7 🤫 (Terramaster) mixed 27TB usable
- Archive> multiple LTO5/6 tapes

A QNAP hosts all my personal data and runs automated weekly backups on to a Terramaster nested DSM7 🤫
Quarterly dumps go on to LTO5/6 tapes via Acronis Backup which were supposed to get swapped over regularly and stored externally.

Routing and firewall is handled by an virt. OPNsense (incl. Zenarmor) and a few multi-gig switches.

I host these main services either as LXC or VM:
- OPNsense
- Technitium Cluster (DNS & Ad-block)
- phpIPAM
- Homepage, dashboard
- virt NAS (incl. Plex & Jellyfin)
- Nextcloud
- Vaultwarden, private hosted pw manager
- Immich, automatic private photo & video backup
- Home assistant, monitor solar (i.e. wallbox, batteries)
- Audiobookshelf, web app to manage audiobooks and podcasts
- Paperless ngx
- Uptime Kuma, Beszel, Pulse & CheckMK, monitoring of most services and appliances
- MeTube
- Stirling-PDF

In validation, further testing: NetBox, Homelable, Rackula, Prometheus, Grafanam Helm, Terraform, Ansible

🔭 I’m currently working on (DevOps, Kubernetes home-study):
- Kubernetes cluster: K3S on Debian 13, RKE2 and Rancher w/ Longhorn on Rocky 10
- a few Linux VM to catch up with their latest developments

Do you run a HomeLab? What services do you host? How do you handle constant security updates, downtime and backups?


<img width="2101" height="3736" alt="PVE-cluster-and-PBS" src="https://github.com/user-attachments/assets/e1f59955-0935-4e01-84e7-2c0d0d891070" />

<img width="2101" height="3736" alt="PVE-overview" src="https://github.com/mat-automation/mat-automation/blob/main/3node-homelab-pve-cluster.jpg" />

<img width="2101" height="3736" alt="Homepage-Dashboard-p1" src="https://github.com/mat-automation/mat-automation/blob/main/homepage-p1.jpg" />

<img width="2101" height="3736" alt="Homepage-Dashboard-p2" src="https://github.com/mat-automation/mat-automation/blob/main/homepage-p2.jpg" />


Historically kept
- VMware ESXi 8: Quantum DXi V5000 (De-Dup Appliance)
- Win Srv (DC/DNS) & Win 11 client (i.e. Veeam)
- Heimdall, bookmark manager

Further project plans in the future :
- VMware 9 & Veeam BR trial
