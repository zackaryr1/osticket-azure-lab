<h1>osTicket: Azure Help Desk Lab</h1>

<h2>Description</h2>
Deployed osTicket v1.18.3 on an Azure Ubuntu virtual machine, building a fully operational IT help desk from cloud infrastructure through live ITSM ticket workflows. Provisioned the Azure environment via the Portal (Resource Group, Virtual Network, NSG, and a <b>Standard B2s VM</b>) then installed and hardened a LAMP stack with Apache 2.4, PHP 8.4, and MySQL 8.0. Post-install hardening included removing the setup directory and locking ost-config.php to read-only permissions. The help desk was configured end-to-end: departments, roles, agents, SLA plans across <b>three severity tiers</b> (Sev-A, Sev-B, Sev-C), and custom help topics. Ticket lifecycle workflows were demonstrated through realistic ITSM scenarios covering Tier 1 resolution, cross-team escalation, onboarding, and critical server-down incidents. An Azure auto-shutdown schedule was applied for cost control, keeping the lab cost-efficient between sessions.
<br />

<h2>Languages and Utilities Used</h2>

- <b>Bash / Linux CLI</b>
- <b>Apache 2.4</b>
- <b>PHP 8.4</b>
- <b>MySQL 8.0</b>
- <b>osTicket v1.18.3</b>

<h2>Environments Used</h2>

- <b>Microsoft Azure Portal</b>
- <b>Azure Virtual Machine (Standard B2s, 2 vCPU, 4 GB RAM)</b>
- <b>Ubuntu Server 22.04 LTS</b>

<h2>Architecture</h2>

```
Internet
    |
    | HTTP/HTTPS (ports 80/443) + SSH (port 22)
    |
[Azure NSG]          ← Cloud-level firewall (inbound rules)
    |
[Azure VNet / Public Subnet]
    |
[Ubuntu Server 22.04 LTS VM]   Standard B2s (2 vCPU, 4 GB RAM)
    |
[UFW Firewall]       ← Host-level firewall (defense-in-depth)
    |
[LAMP Stack]
    ├── Apache 2.4   ← Web server
    ├── PHP 8.4      ← Application runtime
    └── MySQL 8.0    ← Database
         |
    [osTicket v1.18.3]
```

<h2>Project Walk-Through</h2>

<p align="center">

Provisioned the Azure Resource Group, Virtual Network, and all supporting resources via the Azure Portal. The resource group serves as the deployment boundary for the entire lab, with the VNet, subnet, NSG, public IP, and VM all scoped within it.<br/>
<img src="screenshots/01-resource-group-overview.png" height="80%" width="80%" alt="Azure Resource Group overview"/>
<br />
<br />

Standard B2s VM running Ubuntu 22.04 LTS with a public IP assigned. The VM overview confirms the machine size, OS image, networking configuration, and subscription assignment before the LAMP stack was installed.<br/>
<img src="screenshots/04-vm-overview.png" height="80%" width="80%" alt="Azure VM overview"/>
<br />
<br />

NSG inbound security rules locked down to three ports: 22 (SSH for administration), 80 (HTTP for osTicket), and 443 (HTTPS). All other inbound traffic is denied by default, implementing defense-in-depth alongside the host-level UFW firewall.<br/>
<img src="screenshots/03-inbound-rules.png" height="80%" width="80%" alt="NSG inbound rules"/>
<br />
<br />

Apache default page confirming the web server is live on the public IP. This validates the LAMP stack base installation and confirms ports 80/443 are reachable through the NSG before deploying the application.<br/>
<img src="screenshots/06-apache-page.png" height="80%" width="80%" alt="Apache default page"/>
<br />
<br />

osTicket prerequisites check showing all required and recommended PHP extensions passing. Confirmed the environment is correctly configured before proceeding with the installer.<br/>
<img src="screenshots/09-all-prereqs-check.png" height="80%" width="80%" alt="osTicket prerequisites check"/>
<br />
<br />

osTicket installation complete. Post-install hardening was applied immediately: setup directory removed and ost-config.php locked to read-only permissions to close the two most common post-deployment vulnerabilities.<br/>
<img src="screenshots/10-os-ticket-complete-install.png" height="80%" width="80%" alt="osTicket install success"/>
<br />
<br />

osTicket agent dashboard showing an active open ticket in the queue. Departments, SLA plans, and help topics were configured before going live, giving the system a production-style structure from the start.<br/>
<img src="screenshots/11-admin-interface.png" height="80%" width="80%" alt="osTicket agent dashboard"/>
<br />
<br />

Agents panel showing configured staff with department assignments, access levels, and account status. The agent hierarchy mirrors a real help desk structure with Tier 1 and escalation paths defined.<br/>
<img src="screenshots/12-agents-list.png" height="80%" width="80%" alt="osTicket agents list"/>
<br />
<br />

End-to-end ticket lifecycle: a password reset request was submitted by an end user locked out after vacation, triaged and assigned to a Tier 1 agent, resolved with internal notes and a customer-facing reply, all within the Sev-C SLA window. Demonstrates first-call resolution workflow.<br/>
<img src="screenshots/14-password-reset-ticket.png" height="80%" width="80%" alt="Full ticket lifecycle - password reset"/>
<br />
<br />

Azure auto-shutdown configured to deallocate the VM nightly. No compute charges accrue between lab sessions, and email notification confirms the shutdown event, demonstrating practical cloud cost management.<br/>
<img src="screenshots/15-auto-shutdown-page.png" height="80%" width="80%" alt="Azure auto-shutdown schedule"/>
<br />
<br />

</p>

<h2>Results</h2>
Successfully deployed and configured a production-style IT help desk environment entirely in the cloud. The project covers the full stack: Azure infrastructure provisioning, network security hardening with layered NSG and UFW rules, LAMP stack deployment, and complete osTicket configuration with departments, agents, SLA tiers, and help topics. Ticket lifecycle workflows were demonstrated through realistic ITSM scenarios spanning Tier 1 resolution, escalation, onboarding, and critical incidents. All resources are cost-controlled via auto-shutdown and can be deallocated between sessions, making the lab fully repeatable at minimal expense.
