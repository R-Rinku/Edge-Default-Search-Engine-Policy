# edge-search-engine-policies

OpenSearch XML definitions for Microsoft Edge enterprise search engine deployment.

## Purpose

This repository provides production-ready OpenSearch 1.1 XML files for common search engines so they can be hosted centrally and referenced in Microsoft Edge enterprise policies.

The layout is designed for clean internal distribution, predictable naming, and easy lifecycle management in Intune, MDM, or other configuration tooling.

## Repository Structure

```text
/policies
  /search-engines
    /google
      google.xml
    /duckduckgo
      duckduckgo.xml
    /yahoo
      yahoo.xml
    /bing
      bing.xml

/docs
  deployment-guide.md
  intune-configuration.md

README.md
agent.md
```

## Hosting the XML Files

Host the XML files on a reliable HTTPS endpoint that is reachable from managed devices. Common options include:

- Azure Blob Storage with static website hosting or a public container behind HTTPS
- IIS with a dedicated site or virtual directory
- Azure Static Web Apps or another internal web host
- A corporate web server behind a trusted certificate

Recommended hosting practices:

- Use HTTPS only
- Keep URLs stable once published
- Apply sensible caching headers if the files rarely change
- Restrict write access to a small admin group
- Validate the XML after every update before publishing

## Intune / MDM Usage

Microsoft Edge can be configured to use a centrally hosted search provider definition through enterprise policy.

Typical deployment flow:

1. Host the appropriate OpenSearch XML file.
2. Copy the file URL for the engine you want to standardize on.
3. Configure the Microsoft Edge policy in Intune.
4. Assign the policy to the desired device or user group.

Example hosted URL:

```text
https://contoso.example.com/policies/search-engines/google/google.xml
```

## Example Policy Value

For a default Google deployment, use the hosted XML URL as the policy value:

```text
https://contoso.example.com/policies/search-engines/google/google.xml
```

See [docs/intune-configuration.md](docs/intune-configuration.md) for a deployment example and [docs/deployment-guide.md](docs/deployment-guide.md) for hosting guidance.
