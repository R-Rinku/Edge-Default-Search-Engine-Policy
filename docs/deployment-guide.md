# Deployment Guide

This guide covers hosting and publishing the OpenSearch XML files in a way that works well for Microsoft Edge enterprise deployment.

## Recommended Hosting Pattern

Place the XML files behind a stable HTTPS URL. A good internal pattern is:

```text
https://contoso.example.com/policies/search-engines/<engine>/<engine>.xml
```

Example:

```text
https://contoso.example.com/policies/search-engines/bing/bing.xml
```

## Hosting Options

### Azure Blob Storage

- Store the XML files in a dedicated container.
- Enable static website hosting or serve through an HTTPS endpoint.
- Use access controls that match your enterprise distribution model.

### IIS

- Create a dedicated site or application path for policy assets.
- Bind the site to a trusted certificate.
- Restrict write permissions to administrators only.

### Other Web Hosts

- Any enterprise web host is acceptable if it supports HTTPS.
- Avoid changing paths after deployment because policy values should remain stable.

## Release Checklist

Before publishing a new XML file:

1. Validate the XML is well-formed.
2. Confirm the `Url` template points to the expected search endpoint.
3. Verify the file is reachable from a managed device.
4. Update documentation if the public URL changes.
