# Nextcloud

The Nextcloud Service: a LAN-only file drive. `nextcloud_hostname` in `inventory/group_vars/nextcloud/vars.yml` sets its hostname. This README writes it as `<nextcloud_hostname>`.

The Service runs as one rootless Podman pod for the Pod Account `nextcloud`. Quadlet units start the pod from systemd. Caddy in the pod terminates TLS. certbot on the Host gets a Let's Encrypt certificate with the Route 53 DNS challenge.

The playbook is `nextcloud/ansible/site.yml`. It targets the `nextcloud` inventory group. The verify playbook is `nextcloud/ansible/verify.yml`. It is read-only.

See `GLOSSARY.md` for the terms and `docs/adr/` for the decisions.

## Prerequisites

Do these steps once, before the first run.

1. Apply the Baseline to the Host. See `baseline/README.md`.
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

## Vault

The Vault file is `inventory/group_vars/nextcloud/vault.yml`. Ansible reads the Vault password from the file that the [root README](../README.md#prerequisites) gives. The Vault file holds these variables:

| Variable | Value |
| --- | --- |
| `vault_nextcloud_aws_access_key_id` | The access key ID of the IAM user |
| `vault_nextcloud_aws_secret_access_key` | The secret access key of the IAM user |

Create the file with:

```sh
uv run ansible-vault create inventory/group_vars/nextcloud/vault.yml
```

Edit the file with:

```sh
uv run ansible-vault edit inventory/group_vars/nextcloud/vault.yml
```

## Run the playbook

Run these commands from the repository root:

```sh
uv run ansible-playbook nextcloud/ansible/site.yml --check --diff
uv run ansible-playbook nextcloud/ansible/site.yml
```

## Verify the Service

Run the verify playbook from a LAN client, after the playbook:

```sh
uv run ansible-playbook nextcloud/ansible/verify.yml
```

It has these checks:

1. TLS: the hostname presents a valid, trusted certificate for that name.

## Certificate renewal

The certbot systemd timer renews the certificate. A deploy hook copies the new certificate to Caddy and reloads Caddy without a pod restart. To test the renewal and the deploy hook, run on the Host:

```sh
sudo certbot renew --dry-run --run-deploy-hooks
```
