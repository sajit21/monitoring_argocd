1. Purpose in one sentence
One place in Git that describes all the monitoring tools for the cluster, plus a repeatable way to add new tenants (teams) without touching the cluster by hand.
You never run kubectl apply on the tenant stuff. You add a file to Git, and the robot does the rest.
2. The "who reads whom" map
YOU (once)
   │  kubectl apply -f root-application.yaml
   ▼
┌─────────────────────────────────────────────────────────────┐
│ root-application.yaml  ← THE ENTRY POINT                    │
│ "watch the folder clusters/rke2-prod, recursively"          │
└─────────────────────────────────────────────────────────────┘
                    │
                    ▼
     clusters/rke2-prod/  (all 4 remaining files get applied)
        │
        ├── platform-project.yaml ──────┐  (permission rulebook)
        ├── tenant-project.yaml ────────┤  (permission rulebook)
        │                               │
        ├── applicationsets/            │
        │    platform-applicationset.yaml  ← uses platform-project + apps/platform/*
        │    tenant-applicationset.yaml    ← uses tenant-project + tenants/* + charts/tenant
        │
        └── (no direct link to policies/ — see below)
The two important "engines" are the ApplicationSets. An ApplicationSet is a machine that manufactures Argo CD Application objects.
3. Connection by connection
A. Platform side (installed once)
platform-applicationset.yaml
   ├── list generator says: kube-prometheus-stack, loki, alloy
   │
   ├── for each name it builds an Application that reads:
   │       external Helm chart repo  (prometheus-community / grafana)
   │     + apps/platform/<name>/values.yaml   ← your custom settings
   │
   └── that Application is governed by platform-project.yaml
       (which says: allowed repo, allowed namespace = monitoring, all kinds allowed)
So the links are:
File	Connected to	Why
platform-applicationset.yaml	platform-project.yaml	via project: monitoring-platform
platform-applicationset.yaml	apps/platform/kube-prometheus-stack/values.yaml	via $values/{{path}}/values.yaml
platform-applicationset.yaml	apps/platform/loki/values.yaml	same
platform-applicationset.yaml	apps/platform/alloy/values.yaml	same
each values file	upstream Helm chart	it's just input settings for that chart
Nothing else reads the apps/platform/ files. They are dead data without the ApplicationSet.
B. Tenant side (one per team)
tenant-applicationset.yaml
   │  git generator scans: tenants/*
   │
   │  finds  tenants/example/  → generates Application "tenant-example"
   │            │
   │            ├── chart to run:  charts/tenant
   │            └── values to use: tenants/example/tenant.yaml
   │
   └── governed by tenant-project.yaml (stricter: only Namespace, Quota,
       LimitRange, ServiceAccount, NetworkPolicy, ConfigMap, Role, RoleBinding)
Links:
File	Connected to	Why
tenant-applicationset.yaml	tenant-project.yaml	via project: monitoring-tenants
tenant-applicationset.yaml	tenants/*/tenant.yaml	git generator discovers the folder, then passes its file as values
tenant-applicationset.yaml	charts/tenant/	the chart path it renders
charts/tenant/Chart.yaml	Argo CD / Helm	says "this folder is a Helm chart"
charts/tenant/values.yaml	all templates	default values
tenants/*/tenant.yaml	charts/tenant/templates/*	overrides those defaults
templates/*.yaml	_helpers.tpl	uses tenant.name and tenant.labels for names/labels
tenants/_template/tenant.yaml	nothing	explicitly excluded from the scan — it's just a copy-me example
Inside the chart, the flow of one value looks like this:
tenants/example/tenant.yaml
   namespaces: [example-prod, example-staging]
              │
              ▼
charts/tenant/templates/namespaces.yaml  → 2 Namespace objects
charts/tenant/templates/resource-quota.yaml → 2 ResourceQuota objects
charts/tenant/templates/limit-range.yaml → 2 LimitRange objects
charts/tenant/templates/service-accounts.yaml → 2 ServiceAccount objects
charts/tenant/templates/network-policies.yaml → 4 NetworkPolicy objects
That is the whole chart. Five templates × N namespaces.
4. The one file that is NOT connected
policies/network/platform-default-deny.yaml
No ApplicationSet, Application, or root path includes policies/. It is just sitting there as a standalone YAML file. It only does something if someone creates an Application for it (or moves it into a watched path).
5. Concrete example: "I want to add team Acme"
1. You copy tenants/_template/tenant.yaml → tenants/acme/tenant.yaml and fill it in.
2. You commit and push to main.
3. root-application notices Git changed; it re-reads clusters/rke2-prod.
4. The tenant ApplicationSet re-scans tenants/*, now sees acme, and generates tenant-acme.
5. tenant-acme tells Argo CD: render charts/tenant using tenants/acme/tenant.yaml.
6. Argo CD applies the Namespaces, Quotas, LimitRanges, ServiceAccounts and NetworkPolicies into the cluster.
Nothing else in the repo needs to be edited. That is the point of the whole design.
6. Directory purpose cheat sheet
Directory	What it really is
clusters/rke2-prod/	The Argo CD control panel: bootstrap, permissions, generators
apps/platform/	Settings files for 3 third-party Helm charts
charts/tenant/	The only chart you own — the tenant blueprint
tenants/	One small input file per team
policies/	Loose standalone manifests, currently unwired
Two gotchas worth remembering:
- The folder name rke2-prod is just a label. The real target is destination.server: https://kubernetes.default.svc inside the YAML files — i.e. the cluster Argo CD is running in.
- grafana.organization in the tenant files is currently ignored. No code in this repo creates Grafana orgs or users.
In short: root-application starts the chain → ApplicationSets are the factories → AppProjects are the rulebooks → charts are the blueprints → tenant YAML files are the fill-in-the-blank forms.