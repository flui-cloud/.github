<p align="center">
  <img src="https://raw.githubusercontent.com/flui-cloud/.github/main/profile/flui-mark.svg" alt="Flui" width="80">
</p>

<h3 align="center">Build your cloud platform on the providers you choose, and on servers you own.</h3>

<p align="center">
  <a href="https://flui.cloud">Website</a> ·
  <a href="https://flui.cloud/#install">Install</a> ·
  <a href="https://docs.flui.cloud">Docs</a> ·
  <a href="https://github.com/flui-cloud/flui-core">flui-core</a>
</p>

Flui turns regional cloud providers and servers you own into one cloud platform. It creates the servers, the private network, the firewall and the certificates, then runs your applications with observability, autoscaling and managed databases built in. You drive it from a dashboard, a CLI or an AI agent, and you never need to know Kubernetes.

Everything runs on infrastructure you own, and every component is open source. Supported today: Hetzner, Scaleway, OVHcloud and any Linux server you can reach over SSH.

If Flui is useful to you, a ⭐ on [flui-core](https://github.com/flui-cloud/flui-core) helps other people find it.

## Where to start

| If you want to... | Go to |
| --- | --- |
| Install Flui | [flui.cloud/#install](https://flui.cloud/#install) |
| Understand how it works | [docs.flui.cloud](https://docs.flui.cloud) |
| Describe an application | [`flui-spec`](https://github.com/flui-cloud/flui-spec) |
| Report a bug or ask a question | [flui-core issues](https://github.com/flui-cloud/flui-core/issues) |

## Repositories

- [`flui-core`](https://github.com/flui-cloud/flui-core): the API and the `flui` CLI. **AGPL-3.0**
- [`flui-dashboard`](https://github.com/flui-cloud/flui-dashboard): the web dashboard. **AGPL-3.0**
- [`flui-spec`](https://github.com/flui-cloud/flui-spec): the open specification of `flui.yaml`, published to npm as [`@flui-cloud/spec`](https://www.npmjs.com/package/@flui-cloud/spec). **Apache-2.0**
- [`bootstrap-scripts`](https://github.com/flui-cloud/bootstrap-scripts): what gets installed on each server. **AGPL-3.0**
- [`flui-demo-app`](https://github.com/flui-cloud/flui-demo-app): a small app with Postgres, Redis and NATS, described in one `flui.yaml`. **MIT**

Framework templates live in the [`flui-template-*`](https://github.com/orgs/flui-cloud/repositories?q=flui-template) repositories: Next.js, Nuxt, Angular, SvelteKit, Astro, Vue, VitePress, NestJS, Spring Boot, Django, FastAPI, ASP.NET Core and a generic Node.js one. `flui app init <framework>` copies one into your project.

## Status

Flui is in **alpha** and moves fast. It runs real workloads every day, and things will still change before 1.0.

## Licensing

The platform (`flui-core`, `flui-dashboard`, `bootstrap-scripts`) is AGPL-3.0: free to self-host and modify, and if you offer a modified version over a network you share its source. The `flui.yaml` specification is Apache-2.0, so any tool can adopt it.

## Contributing

See [`CONTRIBUTING.md`](https://github.com/flui-cloud/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/flui-cloud/.github/blob/main/CODE_OF_CONDUCT.md). Security issues go privately to [security@flui.cloud](mailto:security@flui.cloud), not to a public issue.

Flui is developed in the open. Contributions of every size are welcome: code, docs, provider integrations, templates and bug reports.
