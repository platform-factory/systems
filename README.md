# systems

> **Earlier single-cluster registry.** This repository assigns one namespace to each System. For the management pilot, register domains and workloads in [platform-domains](https://github.com/platform-factory/platform-domains). Each domain has its own namespace per environment. Keep the two registration paths separate.

Register a service by adding one YAML file to [tenants/](tenants/). First, [prepare the team’s Google Group and service repository](#onboarding-a-tenant). The platform reads the file to create a namespace, assign access and configure deployment.

The same file helps during an incident. In a [restart test](https://github.com/platform-factory/platform-factory/blob/main/docs/build-log/m3-approval-boundary.md#c-12--the-spine-joins-an-alert-to-a-team-and-a-repo), an operator followed the namespace label to [svc-hello.yaml](tenants/svc-hello.yaml) and found the owning team and source repository.

[CODEOWNERS](.github/CODEOWNERS) lists the platform team. GitHub requires a pull request to change `main`. Neither approval nor a passing check is mandatory.

```
tenants/                  configured tenants — one file each, read by Argo CD
├── svc-hello.yaml        the first tenant; owned by payments (C-06 and C-27
│                         each moved it to checkout and back)
└── svc-ledger.yaml       the second tenant, onboarded as the C-05 test;
                          owned by checkout (C-24 moved it to payments
                          and back)
retired.yaml              System names that may not be used again yet
scripts/check_tenants.py  the pull-request check (see "The check" below)
tests/check-fixtures/     inputs the check must refuse, and two it must pass
```

Claim numbers such as C-05, grade words such as HELD, and milestone names
such as M2b are defined in the concept repository's
[glossary](https://github.com/platform-factory/platform-factory/blob/main/docs/GLOSSARY.md).

Only a file that matches `tenants/*.yaml` becomes a tenant. The `systems`
ApplicationSet in `platform-config` (`apps/systems.yaml`, sync wave 4 of the
root app-of-apps) uses Argo CD's git files generator on that one pattern and
makes one Application per matching file. The pattern also matches files in
subfolders, so `tenants/` stays flat, and the check below refuses a subfolder
(ADR-0017 §3). A file anywhere else, such as `docs/`, is not a tenant. The
same was true in M2, under the old engine, and it let the second tenant be
prepared in `docs/` and then moved into `tenants/`: the C-05 PR was a
**rename and nothing else**, one file changed. `retired.yaml` is read too, as a
value file for every tenant (see *Retiring the name*).

## What a System is

**Why it exists.** A platform needs one answer to "who owns this, and what
does it get?" Without it, ownership is spread across a namespace here, an IAM
binding there, a CI config somewhere else, and a reorganization becomes a
migration project.

**The mental model.** A System is *one deployable unit with its own
namespace*, and a team is *a field on it*. That is the whole of ADR-0012, and
it is a deliberate choice against the obvious alternative (a namespace per
team, services inside it). The difference shows up the day ownership changes:

| | Team is a System | Team is a field on a System |
|---|---|---|
| Handover of a service | move it to another namespace: redeploy, new image path, new Argo project | edit one line |
| What "identity binds at one point" means | nothing much | the group is resolved in one place, and the platform's charts rebind it everywhere |

So: `svc-hello` is a System named `svc-hello`. The `payments` team owns it.
The C-06 test (M2, September 2026) and the C-27 test (M2b, October 2026) each
moved it to `checkout` and back, and each move was one line in one file
(*Moving a System between teams* below). `tenants/svc-hello.yaml` is always
the live answer. A team may own any number of Systems; a System has exactly
one owning team.
There is no `Team` kind, no team namespace, no team-level cloud resources — a
team *is* a Google Group and nothing else.

**The mechanism.** A tenant file is not applied to the cluster as an object.
The platform reads it as Helm values. For each file, the `systems`
ApplicationSet generates an Application named `<name>-system`, and that
Application renders `platform-config`'s `charts/system` with three value
files, in this order, the last one winning: the tenant file, this repo's
`retired.yaml`, and the environment's facts (`platform-config`'s
`environments/reference.yaml`). The chart's `values.schema.json` checks the
merged result, and Config Connector creates the cloud resources the chart
renders. Nothing in this repo names a Kubernetes or GCP resource. The schema
speaks intent; the chart holds the mechanism.

Until M2b the engine was Crossplane, and each file was applied as a `System`
object that a Composition turned into resources. M2b replaced that with
Config Connector and platform-rendered Helm charts
([ADR-0017](https://github.com/platform-factory/platform-factory/blob/main/docs/adr/0017-config-connector-engine-platform-rendered-forms.md)),
and the tenant files' keys and values did not change for the switch
(ADR-0017 §3; C-26 in the
[M2b build log](https://github.com/platform-factory/platform-factory/blob/main/docs/build-log/m2b-engine-swap.md)).
So each file still starts with `apiVersion` and `kind`, and the schema
requires both, with fixed values. This README as it read under Crossplane is
in git history, at commit `966e87c` (2026-09-27).

## The schema

```yaml
apiVersion: platform.thecloudgeek.io/v1alpha1
kind: System
metadata:
  name: svc-ledger
spec:
  owner:
    team: checkout
    repo: platform-factory/svc-ledger
  tier: standard
  securityTier: internal
  size: S
```

Eleven lines. That is the C-05 measurement, and that is the whole of
`tenants/svc-ledger.yaml` once you strip the explanatory comments the file
also carries.

| Field | Means | Constraints |
|---|---|---|
| `metadata.name` | The System's identity. Becomes the namespace, the Argo `AppProject`, the Artifact Registry repository, the per-System Google service account, and the `platform.thecloudgeek.io/system` label on every Kubernetes object `charts/system` renders. | 6–30 characters, lowercase letters/digits/dashes, a leading letter, and a letter or digit at the end. The floor of 6 and the ceiling of 30 come from GCP's service account ID limit; the character set is the intersection of that with a Kubernetes namespace name. Enforced by `charts/system`'s `values.schema.json` when Argo CD renders the tenant, and by this repo's check on every pull request. A name the schema refuses fails the render, before any object is applied. The schema also refuses reserved names (see *The check*). |
| `spec.owner.team` | The owning team, as a bare name. Resolved by convention to `<team>@<orgDomain>` when the chart renders; `orgDomain` is `thecloudgeek.io` in the reference environment. There is no second file mapping teams to groups, because a second file would be a second binding point. | 2–63 characters that are both a valid Google Group local part *and* a valid Kubernetes label value. The schema enforces the intersection. |
| `spec.owner.repo` | The service's GitHub repo, `org/name`. `charts/system` points the tenant's Argo `Application` at `<gitBase>/<repo>` (`https://github.com/<repo>` in the reference environment), path `k8s/`, revision `main`, and the `<name>-claims` Application reads the service's `claims.yaml` from the same repo. | Carried as the annotation `platform.thecloudgeek.io/repo`, not a label: `/` is not a legal label value. |
| `spec.tier` | Service tier — what the platform owes this System when it breaks. `standard` or `critical`. | May be left out; the chart then uses `standard`. It rides along on labels and in the `platform-system` ConfigMap, and a size-L database needs a `critical` System (ADR-0017 §6). |
| `spec.securityTier` | Data sensitivity. `internal` or `restricted`. | `restricted` is reserved for tighter policy that no milestone builds; both values are accepted today and no policy reads the field. |
| `spec.size` | Quota class `charts/system` maps to a `ResourceQuota`. `S`, `M` or `L`. | A class, never CPU numbers; the numbers live in the chart's `templates/namespace.yaml`. That is what lets a future recipe map a System to a whole GCP project — which has no `ResourceQuota` but still has a size class — without the schema changing. |

## What one file renders

Read this as "what a tenant gets", not as an API you write against. The
authoritative list is `charts/system` in `platform-config` (its README has a
table); this is a summary of it:

- a **namespace** named after the System, labelled with system, team, tier
  and security tier, with Pod Security labels (`baseline` enforced,
  `restricted` warned and audited);
- a **`ResourceQuota`** from the size class, which makes CPU and memory
  limits mandatory for every container;
- two **`NetworkPolicy`** objects, `platform-default-deny` and
  `platform-allow`: no traffic in or out except what the golden path needs
  (C-34);
- a **`RoleBinding`** that gives the team's Google Group the built-in `admin`
  role in the namespace;
- the System's **Kubernetes service account**, mapped to its Google one, and
  a small `database-seed` account, role and binding that the database chart's
  seed Job uses;
- a **`platform-system` ConfigMap** holding the System's facts (team, group,
  registry, Google service account and more) as plain strings, for humans and
  tooling to read;
- an Argo CD **`AppProject`** scoped to the team's repo and that one
  namespace, an **`Application`** syncing the repo's `k8s/` directory into
  it, and a second Application, **`<name>-claims`**, that renders the
  platform's `charts/claims` from the repo's `claims.yaml`;
- an **Artifact Registry repository** named after the System, with the team's
  group granted write access — this is where the service's images live;
- a **Google service account** for the System plus the Workload Identity
  binding that lets the namespace's Kubernetes service account act as it.

The Cloud SQL login grants are not in this list. Since M3 they belong to
`charts/claims`: for each database, two grants for the System's service
account and two for the team's group, each with an IAM Condition that names
that one instance (ADR-0021 §14, C-24).

## Onboarding a tenant

One file, one PR — preceded by two prerequisites that live outside this repo
and are settled once, before the PR:

1. Ask a Workspace admin to create the team's Google Group and nest it under
   `gke-security-groups@thecloudgeek.io` — see *The one manual prerequisite*
   below. Without it the `RoleBinding` applies and binds to nobody. What is
   still **unverified** is how the cloud grants behave without it: nothing
   has yet asked GCP to accept a group principal that does not exist, so "the
   group is a hard prerequisite" is still the instruction rather than a
   measured consequence. Do the groups first.
2. Make sure the service repo named in `spec.owner.repo` exists, with a
   `main` branch and a `k8s/` directory on it. The repo and the branch have
   to exist before the tenant file merges: the `<name>-claims` Application
   reads `claims.yaml` from it, and Argo CD forgives a missing file there but
   not a missing repository or branch (ADR-0017 §4). A missing `k8s/` path
   leaves the tenant's `Application` at sync status `Unknown` with a
   `ComparisonError` until the path lands (argo-cd v3.4.6,
   `util/app/path/path.go`, `controller/state.go:968`, read 2026-09-16), and
   the "usable" bar below needs something to sync.
3. Copy `tenants/svc-hello.yaml` to `tenants/<system-name>.yaml` and edit the
   five fields.
4. Open a PR. CODEOWNERS requests the platform team's review.
5. On merge, the `systems` ApplicationSet generates the tenant's
   `<name>-system` Application, which renders `charts/system`, and Config
   Connector creates the cloud resources. The tenant is usable when a
   `Deployment` from the service repo's `k8s/` is admitted under the tenant's
   `AppProject` and its pod runs. The ApplicationSet's own health does not
   show this: it reads the ApplicationSet's conditions, not its
   Applications'.

Nothing else is a step, and steps 3–5 are the whole of what C-05 (M2) and
C-26 (M2b) timed. If onboarding ever requires a second file in this repo, a
`platform-config` change, or a Terraform apply, that is a regression against
those claims and belongs in the build log.

**Timed under each engine.** Under Crossplane, on 2026-09-16, `svc-ledger`
went from merge to `System` Ready in **4m08s**, most of it Argo CD's roughly
three-minute repository poll, and a placeholder pod ran about five minutes
after the merge. Under Config Connector, on 2026-10-19, a third tenant,
`svc-onboard` (since removed, and its name retired), went from merge to a
running workload in **1m49s to 1m54s**: one sample of a stock nginx, about 35
seconds of it Argo CD noticing the merge. The data and grades are in the
concept repository's M2 and M2b build logs.

## Moving a System between teams

Edit `spec.owner.team`. That is the whole procedure. It was claim C-06's test
in M2 and C-27's in M2b, and C-24 in M3 tested what a move does to another
System's grants.

Changing that one field changes these things, all rendered by the platform's
charts:

1. the `RoleBinding` subject in the namespace;
2. the group in the `AppProject`'s `developer` role (inert until Argo CD has
   single sign-on);
3. the `team` label on everything `charts/system` renders, and the `team`
   cloud label on the registry;
4. the `team` and `group` keys of the `platform-system` ConfigMap;
5. the team's write grant on the System's Artifact Registry repository;
6. for each database the System has, the team's two Cloud SQL login grants
   (`roles/cloudsql.client` and `roles/cloudsql.instanceUser`), rendered by
   `charts/claims`.

Items 1 to 4 update in place. Items 5 and 6 are IAM members, and an IAM
member's fields cannot change: the API server refuses the edit (ADR-0017
§10). So each one carries the team in its object *name*, and a move renders
new members and Argo CD prunes the old ones. For a System with one database
that is three members re-created; for a System with none, one.

Nothing else grants on the team. The namespace, the Artifact Registry
repository, the image paths, the Argo `Application` and the service's own
identity all keep their names, because the name is the System's — not the
team's. The field that changes must not be the field that identifies; that is
also why renaming a System *is* a migration, and a team handover is not.

**What the tests found.** In M2 (C-06, 2026-09-16), under Crossplane, the
first move left the three cloud IAM grants on the old team while every status
the platform shows reported success. That is why the team is in those
members' names. The same tests found that two Systems of one team shared one
project-level grant, so a move could take database login away from the
team's other Systems for a few minutes. C-06 was graded ADJUSTED. In M2b
(C-27, 2026-10-19), the first move re-created three members, and the project
policy changed 236 seconds after the merge; C-27 was graded HELD. In M3 (C-24,
2026-11-03), with each database's grants conditioned on its own instance,
`svc-ledger` moved from `payments` back to `checkout` while `svc-hello`'s four
grants were present in all 75 polls; C-24 was graded HELD. The detail of each
run is in the concept repository's M2, M2b and M3 build logs.

## Removing a System

Deleting the file is **not** the clean inverse of adding it, and the
difference is deliberate (ADR-0015, ADR-0019 §1).

A merge deletes nothing by itself. The `systems` ApplicationSet creates and
updates Applications but never deletes one, so removing a tenant file leaves
the tenant's Applications and namespace standing. In M2b's test (2026-10-29),
60 seconds after the merge that removed `svc-onboard`, all three of its
Applications and its namespace were still there. Removing a System is a PR,
then a person's step (`platform-config`'s `charts/system` README has the
detail):

1. **One PR to this repo** removes `tenants/<name>.yaml` and adds `<name>` to
   `retired.yaml` (*Retiring the name*, below).
2. **If the System has databases,** a person runs
   `argocd app delete <name>-claims` and waits until it is gone.
3. **Then** `argocd app delete <name>-system`. That removes the namespace and
   every non-durable object in it, the Google service account among them.
   One grant can be left behind: the team's writer grant on the registry, if
   the registry's object goes first. The runbook removes it with the
   registry.

It does **not** delete the durable resources — the Artifact Registry
repository, and any Cloud SQL instance the tenant claimed. Config Connector
abandons them instead of deleting them, and the engine's own identity has no
permission to delete a repository (ADR-0015 §1, ADR-0018). Removing them for
real is a deliberate `gcloud` act, performed after the claim is gone and
recorded (ADR-0015 §5). Orphans are findable: the registry and each database
instance carry a `system` cloud label, and one whose System no longer has a
file is the list the runbook works from.

Re-adding a file with the same name **adopts** the surviving repository and
instances rather than creating new ones: Config Connector finds a cloud
resource by its name, and the names come from the System's name. That is the
same mechanism that makes a cluster rebuild adopt instead of duplicate, which
is also why a System's name is immutable.

### Retiring the name

Adoption by name has a second edge. A *new* System that took a removed
System's name would adopt the old one's registry, database instances and
database user, and its service account would log in as that user (ADR-0017
§9). So a removed System's name is retired until its durable resources are
gone:

1. The PR that removes `tenants/<name>.yaml` adds `<name>` to
   [`retired.yaml`](retired.yaml) in the same PR. The check below fails a PR
   that removes or renames a tenant file without doing so.
2. Once a person has deleted the last durable resource carrying the name
   (ADR-0015 §5's runbook), a later PR takes the name off. The check does not
   police this step.

Bringing the *same* System back on purpose, so that it adopts its own data, is
one PR that restores its file and takes its name off the list. The check
prints a note whenever a name leaves the list, so the reviewer sees which case
it is.

`retired.yaml` sits at the repo root, never under `tenants/`, because
everything under `tenants/` is read as a tenant. Every tenant's render reads
it as well: `charts/system`'s `templates/guard.yaml` fails the render of a
System whose name is on the list.

## The check

[`.github/workflows/check.yml`](.github/workflows/check.yml) runs
[`scripts/check_tenants.py`](scripts/check_tenants.py) on every pull request
and every push to `main`. It checks that:

- `tenants/` holds only `*.yaml` files, and no subfolders;
- each file is one YAML document, with no empty document before or after it,
  holding one `System` with exactly `apiVersion`, `kind`, `metadata` and
  `spec` at the top, and a file name equal to `metadata.name`;
- the name and the five fields follow the System's rules: the same name
  pattern and the same allowed values as `charts/system`'s schema;
- `retired.yaml` is well formed and names no System that still has a file;
- on a pull request, every tenant file the PR removes or renames has its name
  added to `retired.yaml`.

Before it checks the repo, it runs itself against
[`tests/check-fixtures/`](tests/check-fixtures). Each `must-fail` case has to
be refused, by the rule its `expect` file names, and each `must-pass` case has
to pass. A check that has never been seen to fail is not evidence (ADR-0019
§4). To run it locally: `python3 scripts/check_tenants.py --self-test`, then
`python3 scripts/check_tenants.py`.

The check is advisory: this repo's ruleset requires a pull request but no
passing check, so a red result does not block a merge. (`edge-config`'s
ruleset, by contrast, does require its `route files` check, as ADR-0021 §10
decided.) Reserved and colliding System names (`argocd`, a name ending in
`-system`, and the rest of ADR-0017 §6's list) are deliberately not checked
here. That list is kept in one place, `charts/system`'s `values.schema.json`
in `platform-config`, which refuses such a name when Argo CD renders the
tenant. So a PR that adds one passes this check and fails at render, after
the merge.

## The one manual prerequisite

**The team's Google Group must already exist, and must be nested under
`gke-security-groups@thecloudgeek.io`.**

This is a Google Workspace admin task and it is outside the paved road —
stated here rather than hidden, because it is the one step a platform
engineer cannot do from a PR.

**How it was actually done on 2026-09-16**, because the commands are not quite
the obvious ones. The Cloud Identity API had to be enabled by hand first
(`gcloud services enable cloudidentity.googleapis.com`), and then **every**
`gcloud identity groups` call needed an explicit `--billing-project`: Cloud
Identity bills a quota project, and this identity's *default* quota project
resolves to a project it cannot use, so without the flag the calls fail for a
reason that has nothing to do with groups. The full command list lives in
`platform-bootstrap`'s README, Runbook step 5A. Three groups were created —
`gke-security-groups@`, `payments@`, `checkout@` — with the two team groups
nested inside the umbrella.

One wrinkle to clean up after: creating the umbrella group makes the creator a
direct `OWNER`/`MEMBER` of it, and GKE's rule for `gke-security-groups` is that
it contains groups only. That direct membership was still in place at the end
of the day and should be removed. A related trap, learned the same day: a
project **owner** cannot be the test subject for any of this, because IAM
grants an owner everything regardless of what RBAC says.

The details that matter:

- The umbrella group's name must be exactly `gke-security-groups`. GKE
  requires that literal local part; it is not a convention.
- Team groups are **nested groups** of the umbrella, never individual users.
  GKE resolves a user's access by checking whether they are in a group that
  is nested under the umbrella.
- Both the umbrella and each team group need the "View Members" permission
  set for group members, or GKE cannot read the membership.
- Group names in RBAC are **case-sensitive**. `charts/system` uses the team
  field verbatim, and its schema keeps team names lowercase.
- Membership changes take a few minutes to propagate, plus up to an hour of
  credential caching. When testing a handover, expect to wait.
- Deleting one of these groups later breaks every binding that references it.

Once a team group is nested under the umbrella, its members can *authenticate*
to the cluster and see nothing. GKE requires `container.clusters.get` before
any RBAC is evaluated, and `platform-bootstrap`'s layer 0 grants
`roles/container.clusterViewer` once, to the umbrella group. So the
*authentication* hop is granted once and a team handover never touches it.
The only cloud IAM a handover does move is what the platform's charts render
with the team in it: the registry writer grant, and each database's two
Cloud SQL login grants. The engine's own identity may change project-level
grants only under an IAM Condition that permits exactly those two Cloud SQL
roles and nothing else (ADR-0013 §6, kept by ADR-0018; the grant is in
`platform-roles`).

**This is less settled than it first looked.** With a real user token,
`kubectl auth whoami` returned groups
`[gke-security-groups@, payments@, checkout@, system:authenticated]` — so GKE's
Google Groups integration does put a real user's groups into the token [C].
But that user created all three groups and is a *direct* member of each, so
it never tested the thing this design rests on: access inherited through a
**nested** group. The second test identity — a
non-owner, external consumer account, nested two groups deep — was refused at
the cluster's DNS endpoint with HTTP 403, and `gcloud container clusters
describe` said `Required "container.clusters.get"`, and was still refused on
2026-09-17, about nineteen hours after the membership was added — so this is
not propagation delay. Google's own Cloud Asset analyzer disagrees: `gcloud
asset analyze-iam-policy --expand-groups` lists that account as holding
`container.clusters.get` through `group:gke-security-groups@` on
`roles/container.clusterViewer`. Policy Troubleshooter answers
`MEMBERSHIP_UNKNOWN_INFO_DENIED`. **The analyzer says yes and the runtime says
no, and that is UNRESOLVED.** Checked again on 2026-09-17 with no cluster
running: IAM refuses that account even a plain `gcloud projects describe`, so
the refusal is IAM's, not the cluster's. It is the only identity that depends
on nesting, and it is also external, so the two causes cannot be separated
yet. **Explained later the same day:** added *directly* to the umbrella group, the
same account was let in within 23 seconds. Google documents why the nested
route failed — *"external nested members are filtered out"* of an internal
parent group (Workspace Admin Help, "Add a group to another group"). So:

- **Put people in team groups with their domain identity.** A contractor or
  partner on an outside account is filtered out of `gke-security-groups@`
  when they arrive through a team group, and will be refused at the cluster
  with no useful message. They need a domain identity, or a direct grant.
- **For domain users, nesting is what Google documents, and it is still not
  positively tested here** — the only domain user so far created all three
  groups and is a direct member of each. If a domain developer who is only in
  a team group cannot reach the cluster, the fallback ADR-0012 §5 names is to
  grant the cluster role to each team group directly.
- **Removing someone from a group is not instant.** Access granted through a
  group appeared in seconds; after the membership was removed it lingered for
  a while (the design seed's M2 build log has the measurement).

## About Platform Factory

[Platform Factory](https://github.com/platform-factory/platform-factory) · [How it was built](https://github.com/platform-factory/platform-factory/blob/main/docs/archive/README.md#how-this-was-built) · [Apache 2.0](LICENSE) · [Attribution](NOTICE) · [Citation](CITATION.cff)

## Status

**Status, 2026-11-28:** milestones M1, M2, M2b and M3 are closed. The files
declare two tenants: `svc-hello`, owned by `payments`, and `svc-ledger`,
owned by `checkout`. The cluster is torn down between test sessions on
purpose, so nothing here is running unless a session is under way.

What this repo has been used to test, with the grades from the concept
repository's build logs:

- **M2 (2026-09-16/17, Crossplane):** C-05, a tenant from one file, HELD;
  C-06, a team move as one line, ADJUSTED (*Moving a System between teams*).
- **M2b (2026-10-19 to 2026-10-31, Config Connector):** C-26, the tenant
  files survive the engine swap, HELD; C-27, a team move under the new
  engine, HELD; C-31, the engine on its narrowed roles, HELD, whose test
  onboarded a scratch tenant from one file and offboarded it with the
  PR-then-person steps above.
- **M3 (2026-11-03):** C-24, a team move that leaves another System's
  database grants in place, HELD.

The one prerequisite still manual and outside this repo is the Google Groups.
