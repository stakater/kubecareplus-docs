# Composition of the Service

`Version: 25 Dec 2026`

## Scope of the Service

KubeCare+ covers the core Kubernetes platform layer of the clusters listed in the Order. The Order defines the clusters in scope, the Support Plan that applies, and any add-ons agreed with the Customer.

The core platform layer is:

* Control plane
* Nodes and node groups
* Ingress and router
* Cluster networking and DNS
* Platform storage
* Platform monitoring and autoscaling

The Customer's own applications, their pipelines and their data are not part of the core Service.

## Included Services

The Service includes the following:

1. Monitoring of the health of the clusters, and responding to failures and errors in their operation in accordance with the rules defined in these Terms.

1. Incident response within the response times set out in the [Service Level Agreement](./sla.md), including root cause analysis and a post-incident report.

1. Planned upgrades of the cluster and its platform components, carried out in agreed change windows as described in [Updating Clusters](./updating-clusters.md).

1. Tracking and patching of security vulnerabilities affecting the platform layer.

1. A monthly report covering cluster health, security posture, cost and recommendations.

1. Monthly cost optimisation analysis, including rightsizing recommendations.

1. Addressing support tickets from Customer representatives.

## Add-On Services

Work beyond the core platform layer is not included in the Service and is scoped with the Customer as an add-on under a separate Order. Add-ons are agreed case by case according to what the Customer's platform requires.

## Delivery of the Service

Stakater delivers the Service using software agents that run inside the Customer's clusters. Alerts raised by those agents are sent outbound to Stakater. Stakater does not require inbound network access, standing administrative credentials, or a site-to-site VPN in order to deliver the Service. Access needed for planned work is granted by the Customer for an agreed window and withdrawn afterwards, as described in [Technical Support](./technical-support.md).

The Customer agrees that the Service is carried out using Stakater's software tools that operate on an "as is" basis.

The Customer undertakes to take into account the recommendations of Stakater concerning the operation of the clusters maintained by Stakater. These recommendations are aimed at preventing possible failures of the clusters maintained by Stakater. The Customer shall be responsible for any risks arising due to ignoring such recommendations.

The liability of Stakater is limited as set out in the Service Agreement. Stakater shall not be held liable for losses incurred by the Customer in connection with the provision of the Service.
