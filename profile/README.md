<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
  <img alt="ValMatik" src="assets/logo-light.svg" width="320">
</picture>

[Website](https://valmatik.com) · [X-Ray playground](https://valmatik.com/#playground) · [Documentation](https://valmatik.com/docs/) · [Launch film](https://valmatik.com/#overview) · [Contact](https://valmatik.com/#contact)

</div>

Zero-dependency Rust and WebAssembly tools for validating electronic invoices (W3C XSD 1.0, ISO Schematron, XPath 2.0) and inspecting rule failures locally.

### Repositories

- [valmatik/valmatik](https://github.com/valmatik/valmatik): Core open-source workspace (`Apache-2.0 OR MIT`). Includes the SIMD XML/JSON tape indexer (`valmatik-tape`), W3C XSD 1.0 engine (`valmatik-xsd`), 16-byte Schematron/XPath 2.0 bytecode VM (`valmatik-rules`), read-only X-Ray visual inspector, static rule prover (`valmatik prove`), offline PII anonymizer, and XML Language Server (`LSP`).
- [cannmatik/e-invoicing-test-fixtures](https://github.com/cannmatik/e-invoicing-test-fixtures): Privacy-safe synthetic test fixtures for EN 16931 and Peppol profiles.
- [cannmatik/einvoice-action](https://github.com/cannmatik/einvoice-action): GitHub Action for automated invoice validation in CI.

Maintained by [Can Matik](https://github.com/cannmatik).
