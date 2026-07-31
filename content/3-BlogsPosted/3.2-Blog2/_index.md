---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS Cost Optimization: Looking Beyond the Monthly Bill

![Blog post published on the AWS Study Group VN Facebook group](/images/BlogsPosted/blog2.png)
*Posted to the AWS Study Group VN Facebook group.*

When cloud spending increases, it is tempting to immediately search for unused resources, smaller instance types, or the most expensive service in the account. Those actions can reduce the bill, but they do not automatically mean the workload is being run efficiently.

Cost optimization is not simply about making AWS cheaper. A system that costs less but becomes slower, less reliable, or harder to maintain may create a bigger problem for the business. The better goal is to spend the right amount for the value the workload produces.

The AWS Well-Architected Framework treats cost optimization as an ongoing practice. Before cutting resources, a team should understand:

* which services and workloads are creating cost;
* who owns those resources;
* what business result the spending supports;
* whether the current resource size still matches real demand.

## 1. Understand where money is going

An AWS bill can contain many accounts, environments, teams, and services. Looking only at the final number is not enough because it does not explain which workload caused the change or who should review it.

To make cost visible, resources need context. Tags are often used for this purpose, but they are only one part of the solution. Account structure, AWS Cost Categories, and billing reports can also help split cost by product, team, environment, or business unit.

For example, one database may be connected to:

* a payments team;
* a checkout feature;
* a production environment;
* a digital commerce cost center.

Finance may want cost grouped by cost center, while engineers need to see cost by workload. Product owners may care about cost per product. A useful cost-allocation model should support these different views.

Cost visibility is not only for reporting. When a team can see the cost of what it owns, it can make better decisions before the bill becomes a problem.

## 2. Compare cost with output

A larger bill is not always a negative sign. If usage grows faster than spending, the workload may actually be more efficient.

For example, a system that costs $100 to process 10,000 transactions has a cost of $0.01 per transaction. If the next month costs $120 but processes 15,000 transactions, the total bill is higher, but the cost per transaction falls to $0.008.

This is why cost should be measured together with output. Depending on the workload, useful metrics may include:

* cost per transaction;
* cost per customer;
* cost per processed document;
* cost per completed order.

Technical metrics such as CPU, memory, and request count are still important, but they do not show business value by themselves. A better question is:

> What useful result does the workload produce for the amount of money spent?

## 3. Match capacity with actual usage

One reason teams use cloud is the ability to change capacity when demand changes. However, that benefit only appears when the team understands the workload's usage pattern.

Development and testing environments are a simple example. If they are only used during office hours, running them all night and all weekend wastes money. Scheduling them to stop outside working hours can reduce cost without changing the application.

Production systems need more careful handling. Traffic may change by hour, season, campaign, or user growth. If demand is predictable, scheduled scaling can prepare resources before peak time and reduce them afterward. If demand is less predictable, Auto Scaling can react to metrics such as CPU, request count, queue depth, or latency.

Low average utilization does not always mean waste. Some systems need spare capacity for peak traffic, availability targets, or failure recovery. The goal is not to use the fewest resources possible, but to avoid both extremes:

* **over-provisioning:** paying for more capacity than the workload needs;
* **under-provisioning:** saving money in a way that hurts performance or reliability.

## 4. Give cost a clear owner

In traditional infrastructure, purchasing hardware usually requires approval from several teams, so responsibilities are visible. In the cloud, engineers can create resources quickly, and spending can change just as quickly.

Because cloud cost is connected to many decisions, no single team has the full picture. Finance understands budgets and forecasts. Engineering understands architecture and technical trade-offs. Product and business teams understand growth plans and customer demand.

For cost optimization to work, ownership must be clear. In a small company, one person may coordinate this work. In a larger company, it may be handled by a FinOps team or a cross-functional group.

The owner or group needs:

* clear goals;
* access to detailed cost data;
* time to review and act;
* a regular meeting or review process;
* support from leadership.

Without ownership, cost optimization easily becomes something everyone agrees is important but nobody consistently handles.

## 5. Make cost part of daily engineering

Many teams only focus on cost after an unexpected bill spike. At that point, the work becomes reactive: delete unused resources, reduce instance sizes, or ask teams to cut spending quickly.

That can help in the short term, but it is not a stable way to manage cloud cost. A healthier approach is to think about cost whenever a team:

* designs a new workload;
* changes architecture;
* creates a test environment;
* releases a feature;
* chooses a service or pricing model.

Engineers do not need to become finance specialists. They only need enough visibility to understand the cost impact of their decisions and know when to involve finance or product owners.

For example, before increasing the size of a database, the team should ask whether the issue is truly capacity, how much the change will cost, whether it improves user experience or business output, and whether there is a simpler alternative.

## 6. Review regularly, but be practical

AWS services, pricing options, and workload requirements all change over time. A configuration that fits today may not fit later, so cost review should happen regularly.

High-cost or fast-changing workloads should be reviewed more often than small, stable workloads. Still, optimization should be practical. Switching services or changing architecture takes engineering time, testing, training, and operational risk.

Before making a change, the team should record the current cost and the output being produced. After the change, the same metrics should be measured again. This helps confirm whether the optimization actually improved efficiency.

There are also situations where the cheapest design is not the best immediate choice. During a launch, migration, or experiment, a team may accept extra capacity to move faster. The important part is to revisit the decision later instead of letting temporary choices become permanent waste.

## Conclusion

AWS cost optimization starts with understanding cost, ownership, demand, and business value. It is not only about cutting resources when the bill increases.

When cost is reviewed regularly and connected to engineering decisions, optimization becomes a normal part of running cloud workloads instead of an emergency reaction.

*Reference: AWS Well-Architected Framework – Cost Optimization Pillar.*

**Reference link:** <https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html>
