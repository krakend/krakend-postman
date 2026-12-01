# krakend-postman

Generates a Postman collection from a KrakenD configuration, with one request per endpoint, grouped in folders if you configure them.

- **Powers:** [Postman collection generation](https://www.krakend.io/docs/enterprise/developer/postman/) in KrakenD Enterprise
- **Config namespace:** `documentation/postman`
- **Go module:** `github.com/krakend/krakend-postman/v4`

> [!IMPORTANT]
> **This library is open source, but the feature is only built into [KrakenD Enterprise](https://www.krakend.io/enterprise/).** KrakenD Community Edition doesn't include it: the `krakend generate postman` command isn't available, and CE ignores the `documentation/postman` namespace.
>
> **Using KrakenD Enterprise?** You don't need this repository. Run `krakend generate postman` as the [documentation](https://www.krakend.io/docs/enterprise/developer/postman/) explains.

## For Go developers

The library itself is Apache 2.0 and works with the [Lura Project](https://luraproject.org/), the open source framework KrakenD is built on. To use it in your own Lura-based gateway or tooling:

```bash
go get github.com/krakend/krakend-postman/v4
```

## Contributing

Bug reports and pull requests for the library are welcome in this repository. For questions about the `krakend generate postman` command, KrakenD Enterprise customers should use their usual [Enterprise support](https://www.krakend.io/support/) channel.

## License

Apache 2.0. See [LICENSE](LICENSE).
