# Infrastructure on Axiom Cloud

**Status: Experimental.**

An Axiom Cloud variant of [`infrastructure-shop`](../infrastructure-shop)
declaring the managed database (`postgres17` on the `pro` tier), secret and
identity on `ProviderKind.axiomCloud`. (`axiomCloud` realises `sqlDatabase`,
`secret`, `identity`, `workload` and `site`; storage buckets, queues and
collections stay on AWS or GCP.)

The `dev` environment runs an emulated local Axiom Cloud; `production` targets
a placeholder `cloudProject` parameter (no real account or secrets).

## Offline checks

```sh
cd infra
axiom infra check
axiom infra build
axiom infra fmt --check
axiom security check . --fail-on-warning
```

Pricing is not part of this example.
