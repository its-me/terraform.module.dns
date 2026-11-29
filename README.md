# terraform.module.dns

Terraform module that manages record sets in a Cloud DNS managed zone, and optionally
the zone itself.

By default (`create_zone = false`) the zone must already exist, for example one created
when the domain was registered; the module only reads it back. Either way, the module
manages only the records listed in `records`. Every other record in the zone (MX, TXT,
unrelated subdomains) is left alone.

## Usage

```hcl
module "dns" {
  source = "git::https://github.com/its-me/terraform.module.dns.git?ref=v0.1.0"

  project_id = "my-project"
  zone_name  = "example-com"

  records = {
    docs-a = {
      name    = "docs.example.com"
      type    = "A"
      rrdatas = ["203.0.113.10"]
    }
    docs-aaaa = {
      name    = "docs.example.com"
      type    = "AAAA"
      ttl     = 600
      rrdatas = ["2001:db8::10"]
    }
  }
}
```

Record keys are arbitrary labels, so one hostname can have several record types.
Names may be given with or without the trailing dot.

To create the zone as well, set `create_zone = true` and `dns_name = "example.com."`,
then point the domain's registrar at the `name_servers` output.

## Inputs

| Name | Description | Default |
|---|---|---|
| `project_id` | GCP project ID of the zone. | required |
| `zone_name` | Managed zone resource name, e.g. `example-com`. | required |
| `create_zone` | Create the zone (`true`) or read back an existing one (`false`). | `false` |
| `dns_name` | Zone DNS suffix with trailing dot; required with `create_zone`. | `null` |
| `description` | Zone description; only used with `create_zone`. | `"Managed by Terraform."` |
| `records` | Map of label to `{ name, type, ttl (300), rrdatas }`. | `{}` |

## Outputs

| Name | Description |
|---|---|
| `zone_name` | Managed zone name. |
| `zone_dns_name` | Zone DNS suffix, e.g. `example.com.`. |
| `name_servers` | Zone name servers; only needed when the zone is first created. |
| `record_ids` | Map of record label to record set ID. |

## Requirements

- Terraform >= 1.7.0
- `hashicorp/google` >= 6.20.0

## License

[MIT](LICENSE)
