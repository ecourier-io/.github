<p align="center">
  <a href="https://ecourier.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ecourier-io/.github/main/profile/logo-dark.svg">
      <img alt="eCourier" src="https://raw.githubusercontent.com/ecourier-io/.github/main/profile/logo.svg" height="56">
    </picture>
  </a>
</p>

<p align="center">
  <b>E-invoicing API for Peppol and NemHandel.</b><br>
  Send and receive invoices across Europe with one integration.
</p>

<p align="center">
  <a href="https://ecourier.io?utm_source=github&utm_medium=readme&utm_campaign=org_profile&utm_content=website">Website</a> ·
  <a href="https://docs.ecourier.io?utm_source=github&utm_medium=readme&utm_campaign=org_profile&utm_content=docs">Docs</a> ·
  <a href="https://docs.ecourier.io/api-reference/v1?utm_source=github&utm_medium=readme&utm_campaign=org_profile&utm_content=api_reference">API reference</a> ·
  <a href="https://app.ecourier.io/register?utm_source=github&utm_medium=readme&utm_campaign=org_profile&utm_content=sandbox_signup">Get a sandbox account</a>
</p>

---

eCourier is a certified Peppol Access Point based in Denmark. We give software companies, ERPs and platforms one REST API to send and receive invoices, credit notes, orders and other business document types, including responses, on the Peppol network and Danish NemHandel.

- **API-first.** Built for developers. Most customers never touch the UI.
- **XML or JSON.** Send Peppol BIS or OIOUBL as XML, or use our simple JSON format for basic invoices from a webshop or small integration.
- **Participant registration handled.** We register your customers on NemHandel and Peppol, so they can receive.
- **Sandbox and live modes.** Build against test, switch a key to go live.
- **Simple pricing.** Pay per document sent or received. Responses are free.

## SDKs

Official SDKs are pinned below. Using another language? See our [API reference](https://docs.ecourier.io/api-reference/v1), which includes the OpenAPI spec. Tell us what you'd like to see next.

## Quick start

    curl https://api.ecourier.io/v1/documents/xml \
      -H "Authorization: Bearer $ECOURIER_API_KEY" \
      -H "Content-Type: application/xml" \
      -H "Ecourier-Channel: Peppol" \
      -H "Ecourier-Sender-Scheme: GLN" \
      -H "Ecourier-Sender-Id: <your-gln>" \
      -H "Ecourier-Recipient-Scheme: GLN" \
      -H "Ecourier-Recipient-Id: <recipient-gln>" \
      --data-binary @invoice.xml

See the [getting started guide](https://docs.ecourier.io/documentation/getting-started/introduction) for a full walkthrough.

## Support and security

- Customer service: [info@ecourier.io](mailto:info@ecourier.io)
- Found a security issue? Please follow our [security policy](https://github.com/ecourier-io/.github/blob/main/SECURITY.md) instead of opening a public issue.

<sub>eCourier ApS · CVR 41412003 · Copenhagen, Denmark</sub>
