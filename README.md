# terraform-cloudflare-lz-redirect-rules

One zone's `http_request_dynamic_redirect` entry-point ruleset (Single Redirects).

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `rules` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "redirect_rules" {
  source  = "CloudflareLandingZone/lz-redirect-rules/cloudflare"
  version = "~> 1.0"

  zone_id = "0123456789abcdef0123456789abcdef"

  # One dynamic and one static target, so both branches of the target
  # validation are exercised.
  rules = [
    {
      # The request's query string comes first and the fixed parameter is
      # appended, so a deep link's parameters survive the redirect.
      name                  = "Deep link to the booking app (de)"
      expression            = "http.host eq \"www.example.com\" and (http.request.uri.path eq \"/de/book\" or starts_with(http.request.uri.path, \"/de/book/\"))"
      target_url_expression = "concat(\"https://book.example.com/?\", http.request.uri.query, \"&lang=de\")"
    },
    {
      name                  = "Retired help centre"
      expression            = "http.host eq \"help.example.com\""
      description           = "Help moved to the docs site; keep inbound query parameters."
      target_url            = "https://docs.example.com/support"
      status_code           = 301
      preserve_query_string = true
    },
  ]
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
