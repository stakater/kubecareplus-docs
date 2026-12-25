# Service Level Agreement (SLA)

`Version: 25 Dec 2026`

This SLA defines how the service level for KubeCare+ is expressed and measured.

## The Order Governs

The service level that applies to a Customer is the one set out in that Customer's Order. Coverage, response times, and any availability commitment are agreed with the Customer and priced accordingly.

This document defines the standard Support Plans and the way service levels are measured. Where the Order sets out something different, the Order prevails.

## What Stakater Commits To

Under the standard Support Plans, Stakater commits to a response time: the time within which a qualified Stakater engineer begins work on a reported incident or request.

Response time is a commitment to begin work. It is not a commitment to resolve a given incident within a fixed period, because resolution time depends on the nature of the fault and on actions taken in the Customer's environment.

The standard Support Plans do not include a guaranteed availability or uptime percentage. The Customer owns the underlying infrastructure, the network, and the changes made to the environment, and retains the ability to make changes that Stakater neither controls nor approves. Where a Customer requires an availability commitment, it is scoped, agreed, and priced in the Order, and the definitions in [Availability Commitments](#availability-commitments) apply to it.

## Severity Levels

Severity | Definition
--- | ---
Severity 1 — Critical | A production cluster is unavailable, or a core platform component has failed, and no workaround exists.
Severity 2 — High | A core platform component is degraded, or a production workload is materially affected, and a workaround may exist.
Severity 3 — Medium | A fault or question with limited operational impact, including non-production environments.
Severity 4 — Low | A request for information, advice, or a planned change with no operational impact.

A request submitted without a severity level is handled as Severity 3.

Stakater and the Customer may agree to reclassify the severity of a request where the reported impact and the observed impact differ.

## Standard Response Times

Response time is measured from the moment a request is received through a support channel listed in [Technical Support](./technical-support.md), or from the moment an alert raised inside the Customer's cluster is received by Stakater, until a Stakater engineer begins work on it.

Severity | Standard | Premium
--- | --- | ---
Severity 1 — Critical | 1 business hour | 1 hour
Severity 2 — High | 12 business hours | 2 hours
Severity 3 — Medium | 24 business hours | 4 hours
Severity 4 — Low | 24 business hours | 1 business day

On the Standard plan, response times are counted in business hours as defined in [Regular Business Hours of Stakater](./business-hours.md). On the Premium plan, response times are counted in calendar hours and apply at all times.

Response outside regular business hours on the Standard plan, and any response time shorter than those above, are agreed in the Order.

## Availability Commitments

Where the Order includes an availability commitment, the following definitions apply to it:

* [Excused Downtime](https://docs.stakater.com/kubestackplus/legal-documents/sla.html#6-excused-downtime)
* [Monthly Uptime Percentage](https://docs.stakater.com/kubestackplus/legal-documents/sla.html#7-monthly-uptime-percentage)
* [Limitations](https://docs.stakater.com/kubestackplus/legal-documents/sla.html#10-limitations)
* [SLA Exclusions](https://docs.stakater.com/kubestackplus/legal-documents/sla.html#13-sla-exclusions)

Any penalty for failing to meet an agreed availability commitment is set out in the Order.

## Reporting

Stakater reports on incidents, their root causes, and the resulting actions in the monthly report described in [Composition of the Service](./service-composition.md). For each Severity 1 incident, Stakater provides a root cause analysis and a post-incident report.

## Exclusions

The committed response times do not apply where:

* The incident arises from a change made in the Customer's environment that was not agreed with Stakater.
* The Customer's cluster is unreachable by the Stakater agents for reasons outside Stakater's control, including loss of network connectivity or inaccessibility of the underlying infrastructure.
* The incident concerns the Customer's own applications rather than the core platform layer, unless application support has been agreed as an add-on.
* The Customer has not provided the access or information required to begin work on the request.
