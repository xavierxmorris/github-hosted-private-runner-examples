# GitHub-hosted runners with private networking: three migration examples

Keep the GitHub-hosted runner's private address dynamic. Give it a dedicated Azure subnet for access to private services. If a partner needs one stable **public source IP**, provide it at your Azure internet exit, not on the runner. The same workflow works with each profile. Nothing in this example creates infrastructure.

**Start here:** copy the [pilot workflow](.github/workflows/private-network-check.yml) into a **private** repository in your GitHub organization. This public repository is a reference, not a place to run jobs against your network. Do not grant it access to an internal runner group. The example uses manual dispatch only and skips the job unless it is on a private repository's default branch. The real access boundary is the runner group's repository/workflow policy, not the YAML condition.

## Choose the network path

| Profile | Private service path | Internet path | Use when |
|---|---|---|---|
| A. Private access (start here) | Runner subnet -> private endpoint, peered VNet, or VPN/ExpressRoute -> service | Existing approved outbound path to GitHub | All jobs need private services; no partner requires a fixed IP. |
| B. Private + one fixed public IPv4 | Same private paths as A | Runner subnet -> Azure NAT Gateway with one static public IPv4 -> partner | Internet-bound traffic can leave directly. NAT supplies an address, not destination filtering. |
| C. Inspected egress | Private destinations follow approved specific routes; check return routes | Runner subnet route table: `0.0.0.0/0` -> virtual appliance (hub firewall) -> approved public exit | Security requires central domain rules, logging, or an existing shared exit. Allowlist the IP(s) at the actual exit. |

**Do not stack B and C on the assumption the subnet NAT IP will win.** A default route to a virtual appliance or network gateway overrides subnet NAT for that traffic. If your org prohibits new public IP resources, reuse an approved hub exit rather than creating a NAT gateway. An internal service reached privately normally sees a private source (or an appliance's translated private source); allow the dedicated subnet or the actual private source there, not the public NAT IP. An individual runner does not retain one fixed private IP. GitHub's built-in static-IP option cannot be enabled together with Azure VNet private networking.

## Set up the pilot

1. **Network owner:** select a supported Azure region, an existing connected VNet, and an empty dedicated runner subnet. For illustration only: runner subnet `10.42.8.0/26`, internal health service `10.70.4.20:443`, and health URL `https://packages.example.internal/healthz`. Pick non-overlapping ranges from your own address plan. Size the subnet for peak job concurrency plus GitHub's recommended address headroom. Configure DNS so the service name resolves privately and has a trusted TLS certificate.
2. **Network owner:** start with profile A using an explicit outbound path. Deny unsolicited inbound traffic, including from the VNet. Restrict outbound access to approved DNS, the required private services/ports and the current GitHub Actions domains; include other build dependencies only as needed. For B, associate a NAT gateway with exactly one compatible static public IPv4 to the runner subnet. For C, associate a route table pointing the default route at the hub firewall's private IP, confirm peering/forwarding and return routes, and use the firewall's domain rules for GitHub. An NSG alone does not filter by domain.
3. **Azure and GitHub owners:** follow the [GitHub configuration procedure](https://docs.github.com/en/organizations/managing-organization-settings/configuring-private-networking-for-github-hosted-runners-in-your-organization) to register `GitHub.Network`, delegate the subnet, create the Azure network settings resource and use its GitHub ID in **Organization Settings -> Hosted compute networking**. Associate the resulting network configuration with a restricted runner group named `private-ci-linux`. Add a supported GitHub-hosted **Ubuntu larger runner** to that group. Use an organization on GitHub Team or Enterprise Cloud; this example is not for standard hosted runners, macOS or GHES.
4. **Repository owner:** copy `.github/workflows/private-network-check.yml` into a trusted pilot repository on its protected default branch. Grant only that repository access to the group; restrict the group to this reviewed workflow and ref where supported. Do not let untrusted PR code use the group. In **Settings -> Environments**, create `private-network-pilot`, restrict it to the protected default branch, and set the variables below. Do not supply credentials, query strings, or arbitrary dispatch destinations.

| Environment variable | Example / contract |
|---|---|
| `PRIVATE_HEALTH_URL` | `https://packages.example.internal/healthz`. Your own read-only health endpoint returns exactly HTTP 200 without authentication. Replace the example hostname. |
| `PRIVATE_SERVICE_CIDR` | `10.70.4.20/32` or the expected private service subnet. This is the **destination**, not the runner subnet. |
| `EGRESS_ECHO_URL` | Optional. An approved external HTTPS observer at the partner or on the same egress path. It must return only the connection's observed public IPv4 as plain text, uncached. Do not trust client-supplied forwarding headers. |
| `EXPECTED_EGRESS_IP` | Optional. The real static public IPv4 of the NAT or approved hub exit. Set both egress variables for B/C, or neither for A. This pilot checks one IP, not a multi-IP pool. |

## Run and interpret

In **Actions -> Private runner network check -> Run workflow**, select the default branch. The job checks the TLS certificate, the actual connected peer against the private destination CIDR, and HTTP 200. If enabled, a second request checks the public IP reported by your observer. No checkout, cloud login, third-party action, or public IP-lookup service is needed. The workflow makes direct HTTPS connections; it does not use a client-side HTTP proxy or follow redirects.

For example, to pilot **private access first**, set only `PRIVATE_HEALTH_URL` and `PRIVATE_SERVICE_CIDR`. A successful run ends with:

```text
PASS: verified TLS, private destination address, and HTTP 200.
SKIP: fixed public egress was not requested.
```

To extend that same pilot for a **partner allowlist**, have the network owner confirm the actual exit IP and the partner confirm an approved observer. Set both egress variables and rerun without changing the workflow. The private check must still pass; the second line should now read `PASS: the observer saw the expected public source IPv4.` For a **hub firewall**, follow the same steps but use the hub's exit IP and match the test time against the firewall and partner logs.

- **A:** expect `PASS` for private access and `SKIP` for fixed egress.
- **B/C:** expect two `PASS` lines. Repeat on a fresh runner. Confirm the partner's access logs see the same IP; one observer cannot prove the path to every destination.
- **Queued without starting:** check runner-group access, eligible Ubuntu larger runner and network configuration. **Unexpected peer:** check split DNS. **TLS error:** install your approved CA on the image, never disable validation. **Egress mismatch:** check the effective route, firewall SNAT and pool size; do not broaden the partner allowlist just to make the check pass.

This proves read-only network reachability for the named endpoints, not workload authorization, firewall isolation or application parity. Next run one real private package restore or staging deployment using its own least-privilege identity. To roll back, change the workload's `runs-on` back to its original self-hosted target; retain old capacity until cutover is proven. Azure networking and larger runner usage may incur charges.

## Before migrating production

| Decision | Evidence to collect |
|---|---|
| Does the workload still work on a fresh machine? | Run the same revision on both runners. Compare package restore, tests and build artifacts. Do not run a production deploy twice. |
| Can this job reach only what it needs? | Have the network owner review effective routes and firewall rules. Separate build access from production deployment access; do not rely on the job having no secrets. |
| Will the partner allowlist work at peak or after failover? | Confirm all possible source IPs with the network owner. The single-IP assertion in this example is intentionally not a test of a multi-IP pool or failover path. |
| Is cutover reversible? | Preserve the previous runner target and capacity, pilot in staging, then migrate one workflow at a time. |

**Validation boundary:** the probe's pass/fail behavior was exercised offline. The output above is an expected example, not evidence of a live GitHub-hosted runner, Azure network or partner endpoint.

## References (checked 1 December 2026)

- [GitHub: VNet networking, supported runners, static-IP restriction, outbound policy](https://docs.github.com/en/organizations/managing-organization-settings/about-azure-private-networking-for-github-hosted-runners-in-your-organization)
- [GitHub: target a larger runner group](https://docs.github.com/en/actions/how-tos/manage-runners/larger-runners/use-larger-runners)
- [Microsoft: Azure NAT Gateway, explicit egress and routing precedence](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview)
- [Microsoft: private DNS across Azure and on-premises networks](https://learn.microsoft.com/en-us/azure/architecture/hybrid/hybrid-dns-infra)
