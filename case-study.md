# Designing support for a small insurance business

The brief was to keep an insurance business's systems available and plan for failures. Staff needed a way to report problems, IT needed a recovery process, and management needed to keep people informed.

## Incident response

The proposed response followed six stages:

```mermaid
flowchart LR
    A[Identify and report] --> B[Classify impact]
    B --> C[Contain]
    C --> D[Remove the cause]
    D --> E[Restore and validate]
    E --> F[Review and improve]
```

The plan covered malware, ransomware, phishing, data breaches, denial of service, physical damage and power loss. An incident-response team would coordinate the response, IT would contain the problem and restore systems, and management would handle communication. The plan proposed two practice drills a year, with a review after each.

## Recovering the service

The recovery targets were to restore the website within four hours and lose no more than one hour of data. The website, customer database and financial systems took priority. These targets would need to be tested.

The backup schedule used daily incremental backups and weekly full backups, with copies on site and off site. Restored systems would need checking before staff resumed work.

## Capacity and sustainability

As the business grew, it would need more processing power, storage and network capacity. The plan considered virtualisation, cloud services, load balancing and monitoring, along with the cost of equipment, power and cooling.

Repairing equipment, choosing efficient devices and recycling would help reduce running costs and waste.

## Design review

Daily backups do not meet the one-hour data-loss target on their own. The business would need more frequent backups or replication, followed by restore tests. Another option would be to agree a longer data-loss window.

Round-the-clock operation would also need checks for equipment failures, service dependencies, staff cover and planned maintenance. This coursework stops at the planning stage, so there are no measured recovery or availability results.
