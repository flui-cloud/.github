# Flui Cloud
 
**The platform layer on top of your cloud provider.**
 
Flui is an open source platform for running applications. It sits on top of your cloud provider and gives you one way to operate every cloud it supports — the capabilities your provider doesn't ship, and the freedom to grow without rewriting your platform.
 
You bring a credential for one of the integrated cloud providers. `flui env create` returns, about five minutes later, an environment ready to host applications: cluster, ingress, TLS, identity, observability, dashboard — already wired in, driven through the same CLI as the applications themselves.
 
You stay the operator. The servers, the IPs, the data, the kubeconfig — all yours. Move between providers by re-provisioning under a different credential, or run parallel workloads on different providers at the same time.
 
## Where to start
 
| If you want to... | Go to |
| --- | --- |
| **Understand what Flui is** | [docs.flui.cloud](https://docs.flui.cloud) |
| **Try Flui** — install the CLI, create a cluster, deploy an app | [docs.flui.cloud → Getting started](https://docs.flui.cloud/cli/getting-started/) |
| **Self-host the control plane** | [`flui-cloud/core`](https://github.com/flui-cloud/core) |
| **Read the manifest spec** | [`flui-cloud/flui-spec`](https://github.com/flui-cloud/flui-spec) |
| **Contribute** | [`CONTRIBUTING.md`](https://github.com/flui-cloud/.github/blob/main/CONTRIBUTING.md) |
 
## Main repositories
 
- [`core`](https://github.com/flui-cloud/core) — API and CLI. The control plane that orchestrates clusters, builds and deploys. **AGPL-3.0**.
- [`dashboard`](https://github.com/flui-cloud/dashboard) — Web UI counterpart to the CLI, built with Angular. **AGPL-3.0**.
- [`flui-spec`](https://github.com/flui-cloud/flui-spec) — open specification of the `flui.yaml` manifest. Published to npm as [`@flui-cloud/spec`](https://www.npmjs.com/package/@flui-cloud/spec), embeddable in third-party tooling. **Apache-2.0**.
- [`bootstrap-scripts`](https://github.com/flui-cloud/bootstrap-scripts) — cloud-init scripts used by `flui` to provision masters and workers. **AGPL-3.0**.
Framework templates live under [`flui-template-*`](https://github.com/orgs/flui-cloud/repositories?q=flui-template) — Next.js, Nuxt, Angular, SvelteKit, Astro, NestJS, Spring Boot, Django, FastAPI, ASP.NET Core and a generic one. They are discovered automatically by `flui template create`.
 
## Project status
 
Flui is in **alpha**. Functional, self-hostable, and actively developed. Not yet recommended for production while security hardening and the second wave of provider integrations land.
 
Shipped capabilities and the current roadmap live on [flui.cloud](https://flui.cloud/#roadmap).
 
## Licensing
 
The platform components (`core`, `dashboard`, `bootstrap-scripts`) ship under **AGPL-3.0-or-later** — free to self-host, free to modify; redistribution of modified versions over a network requires sharing the source under the same terms.
 
The manifest specification (`flui-spec`) and the framework templates ship under permissive licenses (Apache-2.0 / MIT) so they can be embedded in proprietary tooling without obligation. The split is deliberate: the platform stays in the commons, the contract your applications speak stays free to adopt anywhere.
 
## Maintainer
 
Flui is developed and maintained by Dawit Abate Woldeamanuel, from Italy. Contributions, integrations, and partnerships are welcome.
 
## Contributing and community
 
See [`CONTRIBUTING.md`](https://github.com/flui-cloud/.github/blob/main/CONTRIBUTING.md) for the shared workflow across every project in this org, and [`CODE_OF_CONDUCT.md`](https://github.com/flui-cloud/.github/blob/main/CODE_OF_CONDUCT.md) for the rules of the road.
 
Bug reports and feature requests go on the repository that owns the code; if you don't know which one, open it on [`flui-cloud/core`](https://github.com/flui-cloud/core/issues) and it will be routed.
 
Security disclosures: [`security@flui.cloud`](mailto:security@flui.cloud) — please report privately before opening a public issue.