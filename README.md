# krakend-postman

Generates a Postman collection from a KrakenD configuration, with one request per endpoint, grouped in folders if you configure them.

- **Powers:** [Postman collection generation](https://www.krakend.io/docs/enterprise/developer/postman/) in KrakenD Enterprise
- **Config namespace:** `documentation/postman`
- **Go module:** `github.com/krakend/krakend-postman/v4`

> [!NOTE]
> **Using KrakenD Enterprise?** You don't need this repository. The generator is built into the binary as `krakend generate postman`: see the [documentation](https://www.krakend.io/docs/enterprise/developer/postman/).

## For Go developers

This is a component for the [Lura Project](https://luraproject.org/), the open source framework KrakenD is built on. To use it in your own Lura-based gateway:

```bash
go get github.com/krakend/krakend-postman/v4
```

## Contributing

Bug reports and pull requests are welcome in this repository. For questions about using KrakenD, see the [documentation](https://www.krakend.io/docs/) or open an issue in [KrakenD CE](https://github.com/krakend/krakend-ce/issues).

## License

Apache 2.0. See [LICENSE](LICENSE).
