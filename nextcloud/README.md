# Nextcloud

How to deploy the [Nextcloud Service](GLOSSARY.md), a LAN-only file drive. This README writes the value of `nextcloud_hostname` as `<nextcloud_hostname>`.

The Service runs as one rootless Podman pod for the [Pod Account](GLOSSARY.md). Quadlet units start the pod from systemd. Caddy in the pod terminates TLS. certbot on the Host gets a Let's Encrypt certificate with the Route 53 DNS challenge. The ADRs in [`docs/adr/`](docs/adr/) give the reasons for the decisions about the Service.

| Item | Location | Purpose |
| --- | --- | --- |
| Playbook | [`nextcloud/ansible/site.yml`](ansible/site.yml) | Deploys the Service. It stops on a Host that is not in a supported Platform Group. |
| `nextcloud_supported_platforms` | [`nextcloud/ansible/site.yml`](ansible/site.yml) | The supported Platforms. |
| Verify playbook | [`nextcloud/ansible/verify.yml`](ansible/verify.yml) | Read-only checks that run on the Control Node. |
| `nextcloud` group | [`inventory/hosts.yml`](../inventory/hosts.yml) | The Hosts that run the Service. |
| `nextcloud_hostname` | [`inventory/group_vars/nextcloud/vars.yml`](../inventory/group_vars/nextcloud/vars.yml) | The hostname of the Service. |
| `nextcloud_pod_account` | [`inventory/group_vars/nextcloud/vars.yml`](../inventory/group_vars/nextcloud/vars.yml) | The name of the Pod Account. |
| `nextcloud_caddy_image` | [`inventory/group_vars/nextcloud/vars.yml`](../inventory/group_vars/nextcloud/vars.yml) | The Caddy image, pinned by digest. |
| `lan_ipv4_cidr` | [`inventory/group_vars/all.yml`](../inventory/group_vars/all.yml) | The network that can connect to port 443. |

## Prerequisites

Do these steps once, before the first run.

1. Apply the Baseline to the Host. See [`baseline/README.md`](../baseline/README.md).
2. Create an IAM user for certbot. Attach a policy that permits only these actions:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": ["route53:ListHostedZones", "route53:GetChange"],
         "Resource": "*"
       },
       {
         "Effect": "Allow",
         "Action": "route53:ChangeResourceRecordSets",
         "Resource": "arn:aws:route53:::hostedzone/<hosted_zone_id>"
       }
     ]
   }
   ```

   `<hosted_zone_id>` is the ID of the hosted zone that contains `<nextcloud_hostname>`. Create an access key for the IAM user.
3. Put the access key in the Vault file. See [Vault](#vault).
4. Make a DHCP reservation for the Host on the router. The repository does not record the IP address.
5. In Route 53, create an A record for `<nextcloud_hostname>` that points to the reserved IP address.
6. Make sure that the router does not block DNS answers that point to private IP addresses (DNS rebind protection). On a LAN client, this command must show the reserved IP address:

   ```sh
   nslookup <nextcloud_hostname>
   ```

## First run

Run these commands from the repository root:

```sh
uv run ansible-playbook nextcloud/ansible/site.yml --check --diff
uv run ansible-playbook nextcloud/ansible/site.yml
```

On a new Host, the check run skips the tasks that need the systemd manager of the Pod Account, because the Pod Account does not exist yet. The first run without `--check` gets the certificate and pulls the Caddy image.

## Later runs

Run these commands from the repository root:

```sh
uv run ansible-playbook nextcloud/ansible/site.yml --check --diff
uv run ansible-playbook nextcloud/ansible/site.yml
```

## Vault

The Vault file is `inventory/group_vars/nextcloud/vault.yml`. Ansible reads the Vault password from the file that the [root README](../README.md#prerequisites) gives. The Vault file holds these variables:

| Variable | Value |
| --- | --- |
| `vault_nextcloud_aws_access_key_id` | The access key ID of the IAM user |
| `vault_nextcloud_aws_secret_access_key` | The secret access key of the IAM user |

Run these commands from the repository root. To create the file:

```sh
uv run ansible-vault create inventory/group_vars/nextcloud/vault.yml
```

To edit the file:

```sh
uv run ansible-vault edit inventory/group_vars/nextcloud/vault.yml
```

## Verify the Service

The verify playbook sends its requests from the Control Node, so the Control Node must be on the LAN. Run it from the repository root, after the playbook:

```sh
uv run ansible-playbook nextcloud/ansible/verify.yml
```

The task names in [`verify.yml`](ansible/verify.yml) give the checks.

## Certificate renewal

The certbot systemd timer renews the certificate. A deploy hook copies the new certificate to Caddy and reloads Caddy without a pod restart. To test the renewal and the deploy hook, run this command on the Host:

```sh
sudo certbot renew --dry-run --run-deploy-hooks
```
