# Infrastructure on Axiom Cloud

**Status: not yet available.** The current CLI refuses
`ProviderKind.axiomCloud` with `AIN112` ("available in a later release").

The shop's storage, messaging, secret and database from
[`infrastructure-shop`](../infrastructure-shop), with Axiom Cloud as the only
provider. The live environment needs no account, region or project setting:
it belongs to the Axiom project you are signed in to. The emulated `dev`
environment runs a local Axiom Cloud.

## What runs today

```sh
cd infra
axiom infra fmt --check   # passes
axiom infra check         # fails with AIN112 on the provider line, and only there
```

The examples verifier asserts that refusal. When Axiom Cloud ships, the same
source passes `axiom infra check`, and the verifier's expectation turns into a
plain check.

Workloads and the backend are left out until Axiom Cloud hosting for
workloads ships; pricing is not part of this example.
