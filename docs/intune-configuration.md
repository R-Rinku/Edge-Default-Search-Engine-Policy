# Intune Configuration

This document shows how to use the hosted OpenSearch XML files with Microsoft Edge policy deployment in Intune.

## Policy Overview

Use the Microsoft Edge policy that sets the default search engine behavior for your managed devices. In practice, this means assigning a policy value that points to the hosted OpenSearch XML definition for the approved engine.

## Configuration Steps

1. Open the Intune admin center.
2. Go to **Devices** > **Configuration profiles**.
3. Create a profile for **Windows 10 and later**.
4. Use **Settings catalog** or your preferred Microsoft Edge policy method.
5. Add the search engine policy.
6. Set the value to the hosted XML file URL.
7. Assign the profile to the target group.

## Example Values

Google:

```text
https://contoso.example.com/policies/search-engines/google/google.xml
```

Bing:

```text
https://contoso.example.com/policies/search-engines/bing/bing.xml
```

## Operational Notes

- Use the same URL across environments whenever possible.
- Keep the XML content and the Intune value in sync.
- Test the policy on a pilot group before broad rollout.
