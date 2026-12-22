# Hybrid Kubernetes Disaster Recovery — AWS and Azure

## 1. Project Overview

This repository documents the design, implementation, and practical validation of a hybrid Disaster Recovery (DR) environment for Temenos Quantum Fabric.

The project explores recovery across an on-premises Kubernetes environment, Amazon Elastic Kubernetes Service (EKS), and Azure Kubernetes Service (AKS). It covers infrastructure preparation, application deployment, database recovery, DNS-based traffic steering, TLS, OAuth authentication, monitoring, failover, and failback.

The work was validated through multiple exercises in November and December 2026. Rather than treating DR as a theoretical architecture, the exercises involved deploying standby environments, injecting controlled failures, observing traffic movement, validating application functionality, and restoring the primary environment.

### Project objectives

- Validate application recovery from on-premises infrastructure to AWS.
- Test recovery from AWS to Azure as an additional DR tier.
- Maintain a consistent application endpoint and HTTPS experience across environments.
- Validate Temenos Fabric authentication, OAuth flows, and console functionality after recovery.
- Explore secure private connectivity and MySQL replication between environments.
- Measure failover and failback behavior using monitoring and timestamped evidence.
- Control cloud costs by provisioning temporary resources for testing and removing them after the exercises.

## 2. Technology Stack

| Area | Technologies |
|---|---|
| Container orchestration | Kubernetes, kubeadm, Amazon EKS, Azure AKS |
| Application platform | Temenos Quantum Fabric |
| Container runtime | containerd |
| Container registry | Amazon ECR, private container registry |
| Application packaging | Helm |
| On-premises infrastructure | VMware ESXi, Ubuntu Server |
| Load balancing | HAProxy, Keepalived, AWS Network Load Balancer |
| Ingress | ingress-nginx |
| Networking and security | pfSense, IPsec, strongSwan, AWS VPC |
| DNS and traffic management | Amazon Route 53, Azure Traffic Manager |
| Database | MySQL 8.0 |
| TLS | Let's Encrypt |
| Infrastructure as Code | Terraform (repository development in progress) |
| Version control | Git, GitHub |

## 3. AWS DR Architecture and Implementation

The AWS work evolved through separate implementation phases. These phases are documented independently because they used different connectivity approaches and database recovery methods.

### 3.1 Earlier private-VPC proof of concept

An earlier AWS proof of concept explored a private-cloud DR architecture.

The environment used:
- An Amazon VPC with private subnets.
- Amazon EKS worker infrastructure and a database server in private subnets.
- AWS Virtual Private Gateway and Customer Gateway connectivity to the on-premises environment.
- Private AWS service connectivity through VPC endpoints.
- MySQL binary-log and GTID-based replication between the on-premises primary database and AWS replica.

Five VPC endpoints were created:

1. Amazon S3 Gateway endpoint.
2. Amazon EC2 interface endpoint.
3. Amazon ECR API interface endpoint.
4. Amazon ECR Docker Registry (DKR) interface endpoint.
5. Amazon EKS Auth interface endpoint.

The EKS Auth endpoint is the dedicated PrivateLink endpoint for Amazon EKS Pod Identity. The EKS Pod Identity Agent uses the EKS Auth API, including `AssumeRoleForPodIdentity`, to obtain temporary IAM credentials for workloads. This is distinct from the EKS Kubernetes control-plane API endpoint.

The S3 Gateway endpoint provides private access to S3. S3 is also part of the normal private Amazon ECR image-layer download path, together with the ECR API and DKR endpoints. The EKS Auth endpoint serves the separate Pod Identity credential-delivery function.

This proof of concept also tested MySQL binary-log and GTID replication between the on-premises primary and AWS replica.

*This phase is documented as an earlier technical proof of concept. It is not presented as the architecture used in every subsequent DR drill.*

### 3.2 Personal AWS implementation — strongSwan connectivity

A later implementation was carried out in a personal AWS environment.

AWS Organization Service Control Policy (SCP) restrictions prevented the creation of managed AWS Site-to-Site VPN and Transit Gateway resources. To work around this limitation, an Ubuntu EC2 instance was configured as a custom IPsec VPN gateway using strongSwan and IKEv2.

The implementation included:
- An Ubuntu-based EC2 VPN gateway.
- strongSwan IKEv2 configuration.
- Elastic IP connectivity.
- Disabled EC2 Source/Destination Check for VPN forwarding.
- IPsec connectivity between AWS and the on-premises pfSense firewall.

The tunnel was used to test private connectivity and MySQL replication between an on-premises MySQL primary and an AWS MySQL replica.

Binary-log and GTID-based replication were tested as a separate database synchronization approach.

### 3.3 December 6 — standalone AWS DR activation

The December 6 drill deliberately used a different recovery model.

The strongSwan gateway and persistent VPN tunnel were omitted from this drill to reduce idle cloud costs and validate standalone DR activation.

Instead, the database was seeded using a consistent `mysqldump` backup copied to the AWS database server and restored locally.

The database environment consisted of six Temenos Fabric schemas and 414 tables:

| Schema | Tables |
|---|---:|
| admindb | 104 |
| idconfigdb | 46 |
| kpnsdb | 170 |
| mfaccountsdb | 13 |
| mfconsoledb | 31 |
| mfreportsdb | 50 |
| **Total** | **414** |

The database versions were MySQL 8.0.41 on-premises and MySQL 8.0.46 on AWS.

The environment used a clean baseline installation with a test administrative login and sample application for authentication and console validation. No customer or production data was used.

**Important scope distinction:** the December 6 exercise validated dump-and-restore recovery. It did not claim that continuous MySQL replication was active during that drill.

## 4. AWS DR Validation — November and December 2026

The AWS DR exercise included an earlier validation on November 13 and a more detailed failover/failback exercise on December 6.

### 4.1 November 13 — on-premises to AWS

The November exercise validated recovery from the on-premises environment to the AWS-hosted application stack.

The exercise contributed to the validation of:
- AWS standby application availability.
- DNS-based traffic movement.
- Kubernetes-hosted application recovery.
- Temenos Fabric application accessibility after failover.

The November evidence is retained separately from the December 6 measurements. No timing figures are assigned to this exercise in this document unless supported by its corresponding monitoring records.

### 4.2 December 6 — measured failover and failback

The December 6 exercise tested the full on-premises-to-AWS recovery path and subsequent restoration of the on-premises environment.

The primary application endpoint was monitored while a controlled outage was introduced at the on-premises perimeter.

**Failover procedure**

1. Confirm the on-premises Kubernetes cluster and application were healthy.
2. Confirm the AWS EKS standby application was responding.
3. Verify the primary endpoint and Route 53 health status.
4. Disable the relevant pfSense WAN NAT rule to simulate an on-premises perimeter outage.
5. Observe health-check failure and DNS transition to the AWS Network Load Balancer.
6. Validate the Temenos OAuth login page.
7. Authenticate and verify the Fabric Console and sample application on AWS.
8. Verify EKS pod status, ingress activity, and NLB target health.

**Failback procedure**

1. Restore the on-premises pfSense NAT rule.
2. Confirm the primary endpoint became healthy again.
3. Observe Route 53 transition back to the on-premises endpoint.
4. Verify direct WAN HTTPS access.
5. Verify the HAProxy path and authenticated Fabric Console.
6. Confirm the on-premises Kubernetes application returned to a healthy state.

### 4.3 December 6 — measured results

All measurements below are from the December 6 exercise and are expressed in UTC.

| DR operation | Start | Verified point | Measured duration |
|---|---|---|---:|
| Failover detection and DNS switch | 20:07:31 | 20:10:35 | 3 min 04 sec |
| AWS OAuth login page available | 20:07:31 | 20:12:56 | 5 min 25 sec |
| Failback detection and DNS switch | 20:42:01 | 20:43:33 | 1 min 32 sec |
| On-premises login verified | 20:42:01 | 20:44:33 | 2 min 32 sec |

Additional application verification:
- The full AWS Fabric Console session with the sample application was verified at 20:16:23 UTC.
- Direct on-premises WAN HTTPS access was verified at 20:44:33 UTC.
- The HAProxy VIP path was verified at 20:47:03 UTC.
- The authenticated on-premises console was verified at 20:48:51 UTC.

These figures represent the measured events in this specific drill, not guaranteed recovery-time objectives for every future incident.

## 5. Multi-Cloud DR — AWS and Azure

The multi-cloud exercise extended the recovery design beyond AWS.

It used the on-premises environment as the primary site, AWS EKS as the first recovery tier, and Azure AKS as an additional recovery tier.

### 5.1 Traffic management architecture

The design used:
- Amazon Route 53 for DNS failover and routing.
- Azure Traffic Manager in Priority routing mode.
- The on-premises environment as the primary endpoint.
- AWS EKS and its Network Load Balancer as a recovery endpoint.
- Azure AKS and its public ingress endpoint as an additional recovery endpoint.
- HTTPS monitoring of the application authentication service.

In the tested configuration, Amazon Route 53 provided DNS-based routing for the application endpoints, while an Azure-specific DNS name was configured as a CNAME to the Azure Traffic Manager profile. Traffic Manager used Priority routing to select between its configured on-premises and Azure endpoints according to health-check status. AWS EKS was validated as a separate recovery tier through its Route 53 / Network Load Balancer path.

Azure Traffic Manager monitored the configured HTTPS health-check path and used endpoint priority to determine which healthy endpoint should receive traffic.

The application endpoints used the configured DNS names and corresponding TLS certificate coverage to provide HTTPS access across the recovery environments. The certificate included the primary application hostname and the Azure-specific recovery hostname.

### 5.2 December 15 — three-stage multi-cloud drill

The December 15 exercise validated the complete recovery sequence:

**On-premises → AWS → Azure → On-premises**

The exercise included:

1. Verify the on-premises baseline and application availability.
2. Disable the on-premises pfSense NAT path to simulate an outage.
3. Observe traffic transition to AWS EKS through the AWS NLB.
4. Validate the AWS-hosted Fabric application and console.
5. Move the recovery path from AWS to Azure AKS.
6. Validate the Azure-hosted application and console.
7. Restore the on-premises NAT path.
8. Verify traffic returned to the primary environment.
9. Confirm the final health of all three environments.

The monitoring records captured these key events:

| Event | UTC |
|---|---|
| On-premises baseline returned HTTP 200 | 16:24:46 |
| Simulated outage detected | 16:26:46 |
| AWS NLB endpoint returned HTTP 200 | 16:29:04 |
| Azure AKS endpoint returned HTTP 200 | 16:35:26 |
| On-premises service restored | 16:46:02 |

The exercise demonstrated application availability through the AWS and Azure recovery tiers, followed by restoration of the primary on-premises service.

### 5.3 December 16 — direct Azure recovery drill

The December 16 exercise focused on a separate recovery scenario:

**On-premises → Azure AKS → On-premises**

AWS was isolated from the recovery path for this test so that Azure recovery could be validated independently.

The exercise included:
- Pre-drill validation of Azure Traffic Manager and Route 53.
- Baseline monitoring.
- Controlled outage injection at the on-premises perimeter.
- Monitoring detection of the unavailable primary endpoint.
- Validation of the Azure recovery endpoint.
- Application recovery checks.
- Restoration and verification of the on-premises service.

The monitor captured the simulated outage as an unsuccessful HTTP request, including a `curl` connection-timeout result (`HTTP 000` / `CURL 28`).

The December 16 evidence is maintained separately from the December 15 three-stage drill.

### 5.4 Monitoring evidence

The PowerShell monitoring records collected during the December 15 and December 16 exercises contain 488 samples in total:

- December 15: 350 samples.
- December 16: 138 samples.

The monitoring evidence records endpoint responses and helps establish the sequence of outage detection, recovery endpoint availability, and primary-site restoration.

## 6. Application Traffic Flow

The configured application DNS names and corresponding TLS certificate coverage provided a consistent HTTPS access experience across the recovery environments.

### On-premises path

1. DNS resolves the application hostname to the on-premises endpoint.
2. Traffic reaches the perimeter firewall.
3. pfSense forwards HTTPS traffic to the HAProxy layer.
4. HAProxy and Keepalived provide the on-premises load-balancing path.
5. Traffic reaches the ingress-nginx NodePort.
6. ingress-nginx terminates TLS and routes requests to the appropriate Fabric service.
7. Fabric services communicate with the database tier.

### AWS EKS path

1. Route 53 directs traffic to the AWS Network Load Balancer.
2. The NLB forwards traffic to healthy EKS worker-node targets.
3. Worker-node NodePort traffic is handled by the Kubernetes service networking path.
4. kube-proxy maintains service forwarding rules using Kubernetes Service and EndpointSlice information.
5. Traffic reaches the ingress-nginx controller.
6. ingress-nginx terminates TLS and routes requests to the relevant Fabric service.
7. Fabric services communicate with the AWS database tier.

### Azure AKS path

1. DNS and Azure Traffic Manager direct traffic to the Azure recovery endpoint according to the configured priority and health status.
2. Traffic reaches the AKS ingress endpoint.
3. The ingress layer routes requests to the Fabric application services.
4. Fabric services communicate with the Azure recovery database environment.

The same application hostname and corresponding TLS configuration were used to maintain a consistent external access experience.

## 7. Engineering Challenges and Troubleshooting

The project involved several practical troubleshooting exercises.

| Challenge | Root cause or observation | Resolution |
|---|---|---|
| Managed AWS VPN unavailable | AWS Organization SCP restrictions prevented managed VPN and Transit Gateway creation | Tested a custom Ubuntu EC2 strongSwan IKEv2 gateway |
| Private service connectivity | Private AWS workloads required access to AWS services without relying on public internet paths | Created the required VPC endpoints, including S3, EC2, ECR API, ECR DKR, and EKS Auth |
| OAuth callback loop | Fabric workloads calling the public application hostname could hairpin outside the cluster | Added a CoreDNS rewrite to resolve the hostname to the internal ingress service |
| OAuth token mismatch | Multiple console replicas caused stateful session inconsistencies | Set the console deployment to a single replica for the tested configuration |
| Intermittent NLB browser timeouts | NLB availability-zone targets and the two-node worker arrangement required cross-zone traffic handling | Enabled cross-zone load balancing |
| Stale Route 53 alias after rebuild | Reinstalling ingress-nginx created a new NLB DNS target | Updated the Route 53 alias after rebuilding ingress |
| Orphaned load balancer resources | Removing the cluster without cleaning up ingress resources could leave an NLB behind | Uninstalled ingress-nginx before deleting the EKS cluster |
| Misleading public-IP connectivity tests | Testing the public WAN address from a workstation behind the same NAT path could produce hairpin-NAT failures | Used external validation paths such as AWS CloudShell and out-of-band networks |

These troubleshooting activities helped identify dependencies that are easy to overlook when designing a DR architecture only on paper.

## 8. Security and Operational Considerations

The public repository is intended to demonstrate engineering methods and validation results without exposing sensitive infrastructure information.

The published material excludes:
- Public and private infrastructure IP addresses.
- Cloud account, subscription, and resource identifiers.
- Credentials, passwords, private keys, and certificates.
- OAuth authorization codes, access tokens, and session data.
- Proprietary company configurations and internal documentation.
- Unredacted customer or production information.

The database testing environment used a clean baseline and sample application rather than customer or production records.

Screenshots should be reviewed for sensitive information before publication. Redaction should cover the full value, not merely obscure part of a token, password, account identifier, or address.

## 9. Cost Management

The cloud environments were used as temporary DR test environments rather than permanent always-on production infrastructure.

Cost-control measures included:
- Provisioning EKS and supporting compute resources for planned drill windows.
- Removing temporary AWS resources after validation.
- Removing temporary Azure AKS and supporting resources after testing.
- Retaining only the resources required for ongoing project management and future testing.
- Using database dump-and-restore for the December 6 drill rather than maintaining an always-on VPN and replication path.

The earlier VPN and GTID replication work remains documented as a separate technical capability and potential future recovery approach.

## 10. Repository Structure and Future Improvements

The repository is intended to hold the project documentation, evidence, and infrastructure-as-code development.

Planned structure:

```text
DR-Repo-GitHub/
├── README.md
├── .gitignore
├── dr-plan.txt
├── terraform/
└── docs/
    └── images/
        ├── aws/
        │   ├── 2026-11-13/
        │   └── 2026-12-06/
        └── multi-cloud/
            ├── 2026-12-15/
            └── 2026-12-16/
```

### Future improvements

1. Complete reusable Terraform modules for networking, ECR, VPN gateway, MySQL, EKS, and Route 53.
2. Automate temporary DR environment provisioning and teardown.
3. Implement scheduled encrypted database backup uploads to S3.
4. Evaluate a pilot-light database replication design using GTID replication over the IPsec tunnel.
5. Improve automated endpoint health monitoring and recovery reporting.
6. Evaluate AWS WAF and additional rate-limiting protections for public application endpoints.
7. Expand operational runbooks and repeatability testing.

Terraform automation and the other roadmap items are ongoing improvements; they should not be interpreted as already implemented capabilities.

## 11. Project Outcome

The exercises provided hands-on experience in designing, building, troubleshooting, and validating a hybrid Kubernetes DR environment across on-premises infrastructure, AWS, and Azure.

The work covered:
- Kubernetes application deployment and recovery.
- Private AWS networking and service endpoints.
- IPsec VPN connectivity using strongSwan.
- MySQL binary-log and GTID replication testing.
- Database dump-and-restore recovery.
- DNS failover and failback.
- AWS Network Load Balancer and Azure Traffic Manager.
- TLS and OAuth application validation.
- Kubernetes ingress and service networking.
- Monitoring, evidence collection, and cloud cost control.

Most importantly, the project validated recovery through controlled failure scenarios and application-level checks, rather than relying solely on infrastructure health indicators.

This repository serves as a technical portfolio and an evolving record of practical hybrid-cloud, Kubernetes, and disaster-recovery engineering work.