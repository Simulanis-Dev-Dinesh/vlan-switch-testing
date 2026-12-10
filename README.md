# vlan-switch-testing

CyberCZ sandbox definition for **Enterprise-VLAN-Switch** (apache/mysql-testing pattern).

- Glance image: `Enterprise-VLAN-Switch`
- mgmt_user: `ubuntu`
- flavor: `mcte.webdashboard`
- group: `linux`

Wazuh manager IP and MCTE tags come from `provisioning/playbook.yml`.
Put image-specific behavior in `provisioning/roles/custom-configuration/tasks/custom.yml`.
