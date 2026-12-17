# AWS 3-Tier Zero-Trust Secure Network

This project demonstrates how to build a secure 3-Tier AWS Network without opening SSH (Port 22) or using public IPs on backend servers.

---

## Architecture Overview

Separated the network into three isolated zones inside `secure-prod-vpc` (`10.0.0.0/16`):
1. **Public Subnet (`10.0.1.0/24`)**: Contains NAT Gateway to safely connect private servers to the internet.
2. **Private App Subnet (`10.0.10.0/24`)**: Contains EC2 Server with no public IP and no open SSH ports.
3. **Isolated DB Subnet (`10.0.20.0/24`)**: Contains the Database with zero internet connection.

![AWS VPC Resource Map](./images/aws_resource_map.png)

---

## Verification & Testing

### 1. Database Protection (Least Privilege)
The database only accepts connections from the Application Server (`secure-app-sg`) on Port 3306. All other traffic is blocked.

![DB Security Group](./images/db_sg_inbound_rule.png)

---

### 2. Zero-Trust Access & Outbound Internet Test
* **Keyless Access**: Logged into the private EC2 server directly from the browser using AWS Systems Manager (SSM) without open SSH ports.
* **Outbound Test**: Ran `curl https://checkip.amazonaws.com` inside the private instance.
* **Result**: Verified that the returned public IP (`54.252.40.108`) matched the NAT Gateway's Elastic IP, validating secure one-way outbound internet access.

![Session Manager Terminal Output](./images/session_manager_terminal.png)
![NAT Gateway Elastic IP](./images/nat_gateway_elastic_ip.png)

---

## Resource Clean-Up & Cost Control
Immediately after testing, deleted the NAT Gateway, released the Elastic IP, and terminated the EC2 instance to avoid unnecessary AWS charges.