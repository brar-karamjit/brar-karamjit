<p align="center">
  <img src="./banner-systems.png" alt="Dark isometric systems artwork depicting intake nodes, fiber-optic automation conduits, modular infrastructure, and telemetry panels" width="100%" />
</p>

<h1 align="center">Karamjit Brar</h1>

<p align="center">
  <strong>Infrastructure · Automation · AI Operations</strong><br/>
  <sub>DevOps &amp; Platform Engineering · Toronto, ON</sub>
</p>

<p align="center">
  <a href="https://karamjitbrar.com"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/karamjitbrar/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="#selected-production-work"><strong>Production Work</strong></a> &nbsp;·&nbsp;
  <a href="#selected-projects"><strong>Projects ↓</strong></a>
</p>

<br/>

## Hello, I'm Karamjit

I'm an infrastructure and automation engineer who turns slow, ticket-driven operational processes into self-service tools engineers actually want to use.

My work sits at the intersection of **hybrid cloud & on-prem infrastructure**, **guarded self-service workflows**, and **production AI/ChatOps agents**—connecting Jira, Slack, AWS serverless, CI/CD pipelines, and observability into systems that are safe and simple to operate.

> **My kind of engineering:** fewer manual handoffs, built-in approval & CI guardrails, and platforms that make the next engineer's job easier.

<br/>

## From request to result

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/workflow-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/workflow-light.svg" />
    <img alt="Four-stage infrastructure automation workflow: Intake, Guardrails and Agents, Infrastructure, and Observability with continuous feedback loop" src="./assets/workflow-dark.svg" width="100%" />
  </picture>
</p>

<br/>

## Selected production work

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>AI Engineering Assistant</strong> &nbsp;<code>~2,000 queries/mo</code><br/>
      <sub><em>Built &amp; owned end-to-end</em></sub><br/><br/>
      Slack-integrated LangChain deep agent running internally to debug failed Jenkins builds, draft GitLab infra MRs, manage Jira intake tickets, query Device42 VM metadata, and run network diagnostics—traced in production with LangSmith.<br/><br/>
      <sub><code>LangChain</code> <code>LangSmith</code> <code>Slack</code> <code>Jenkins</code> <code>GitLab</code> <code>Jira</code></sub>
    </td>
    <td width="50%" valign="top">
      <strong>Self-Service AD DNS Automation</strong> &nbsp;<code>2 days → minutes</code><br/>
      <sub><em>Built &amp; owned end-to-end</em></sub><br/><br/>
      End-to-end self-service workflow for on-prem Windows Active Directory A/CNAME records: Jira intake enforces a two-sysadmin approval gate before triggering AWS API Gateway, Lambda, and Jenkins execution.<br/><br/>
      <sub><code>Jira</code> <code>AWS API Gateway</code> <code>Lambda</code> <code>Jenkins</code> <code>AD DNS</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>AWS WorkSpaces &amp; Cost Optimization</strong> &nbsp;<code>$6,000/mo saved</code><br/>
      <sub><em>Built &amp; owned end-to-end</em></sub><br/><br/>
      Built an approval-gated serverless provisioning flow for on-demand WorkSpaces, and analyzed contractor usage metrics to transition 100+ low-utilization workspaces from monthly to hourly billing.<br/><br/>
      <sub><code>AWS WorkSpaces</code> <code>API Gateway</code> <code>Lambda</code> <code>FinOps</code></sub>
    </td>
    <td width="50%" valign="top">
      <strong>Hybrid VM Pipeline &amp; Observability</strong> &nbsp;<code>~90% faster</code><br/>
      <sub><em>Team contributor (pipeline) · Owned end-to-end (observability &amp; diagnostics)</em></sub><br/><br/>
      Helped stabilize and extend an inherited vSphere &amp; GCP VM pipeline with IP/DNS/AD pre-checks and SaltStack/Satellite/Device42 hooks. Also built Datadog AD/DNS log pipelines and a containerized Django network diagnostics app.<br/><br/>
      <sub><code>vSphere</code> <code>GCP</code> <code>SaltStack</code> <code>Datadog</code> <code>Django</code></sub>
    </td>
  </tr>
</table>

<br/>

## Selected projects

<table>
  <tr>
    <td width="33.3%" valign="top">
      <strong><a href="https://github.com/brar-karamjit/devops_tools">Kubernetes GitOps Homelab</a></strong><br/>
      <sub><em>Homelab · Platform Engineering</em></sub><br/><br/>
      3-node k3s cluster on OCI ARM VMs provisioned with Terraform. GitOps delivery via Argo CD ApplicationSets, Istio, cert-manager, External Secrets (Bitwarden), and Prometheus/Grafana.<br/><br/>
      <sub><code>k3s</code> <code>Terraform</code> <code>Argo CD</code> <code>Helm</code> <code>Istio</code> <code>OCI</code></sub>
    </td>
    <td width="33.3%" valign="top">
      <strong><a href="https://github.com/brar-karamjit/orion">Orion</a></strong><br/>
      <sub><em>AI · Operations</em></sub><br/><br/>
      Python deep agent that delegates Kubernetes health checks and troubleshooting to a specialist subagent using read-only <code>kubectl</code> tools for safe cluster inspection.<br/><br/>
      <sub><code>Python</code> <code>AI Agents</code> <code>Kubernetes</code> <code>kubectl</code></sub>
    </td>
    <td width="33.3%" valign="top">
      <strong><a href="https://github.com/brar-karamjit/moment_in_motion">MomentInMotion</a></strong><br/>
      <sub><em>Web · Generative AI</em></sub><br/><br/>
      Django application that recommends personalized activities based on user interests, location, and live weather data powered by generative AI.<br/><br/>
      <sub><code>Python</code> <code>Django</code> <code>APIs</code> <code>GenAI</code></sub>
    </td>
  </tr>
</table>

<br/>

## Toolkit

| Domain | Scope | Technologies |
| :--- | :--- | :--- |
| **Automation & CI/CD** | `Production` | `Python` `Bash` `Groovy` `PowerShell` `Django` `Jenkins` `GitLab CI/CD` `SaltStack` |
| **Cloud & Infrastructure** | `Production` | `AWS (API Gateway, Lambda, WorkSpaces, IAM, VPC)` `GCP` `VMware vSphere` `Terraform` `RHEL` `Ubuntu` `Windows Server / AD DNS` |
| **AI & Observability** | `Production` | `LangChain` `LangSmith` `Slack Bolt` `Datadog` |
| **Kubernetes & GitOps** | `Homelab · CKA` | `Kubernetes (k3s)` `Argo CD` `Helm` `Istio` `cert-manager` `External Secrets` `Prometheus` `Grafana` `OCI` |

<br/>

## Certifications

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <strong>Certified Kubernetes Administrator (CKA)</strong><br/>
      <sub>The Linux Foundation · Jul 2025</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <strong>AWS Solutions Architect – Associate</strong><br/>
      <sub>Amazon Web Services · Jan 2025</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <strong>AWS Developer – Associate</strong><br/>
      <sub>Amazon Web Services · Sep 2024</sub>
    </td>
  </tr>
</table>

<br/>

---

<p align="center">
  <strong>Let's build systems that make the complicated feel simple.</strong><br/>
  <sub>
    <a href="https://karamjitbrar.com">karamjitbrar.com</a> &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/karamjitbrar/">LinkedIn</a> &nbsp;·&nbsp;
    <a href="https://github.com/brar-karamjit">GitHub</a>
  </sub>
</p>
