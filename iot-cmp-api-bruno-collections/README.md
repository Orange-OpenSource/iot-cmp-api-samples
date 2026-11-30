# IoT CMP API – Bruno Collection

> **Orange Developer notice**
>
> The IoT Connectivity Management Platform (CMP) APIs are currently hosted on [Orange Developer](https://developer.orange.com/), the official platform for Orange APIs.
>
> To use these APIs, you need:
> - An account on the Orange IoT Connectivity Management Platform (CMP) portal.
> - A subscription to the appropriate **IoT - Connectivity Management** API offer and offer version on Orange Developer.


This Bruno collection provides sample API requests to help customers test and integrate Orange IoT CMP APIs.

A single collection covers both the **Standard** and **Advanced** offers. Access to each API depends on your subscription.

## API Availability

| API | Standard | Advanced |
|---|:---:|:---:|
| Connectivity Directory | ✓ | ✓ |
| Connectivity Search | ✓ | ✓ |
| Reporting | ✓ | ✓ |
| Session History | ✓ | ✓ |
| SIM Diagnosis | — | ✓ |
| SIM Lifecycle Management | ✓ | ✓ |
| Traffic Tracking | ✓ | ✓ |
| Triggers and Alarms | — | ✓ |


> **Important:** Standard subscribers can use this collection, but cannot access the **Triggers and Alarms** or **SIM Diagnosis** APIs. These APIs require an Advanced subscription. Including requests in the collection does not grant access to the corresponding APIs.

## Collection

| Supported API Offers | Offer Version | Collection Status | Bruno Collection |
|---|:---:|---|---|
| Standard and Advanced | `1.0` | `Current` | [`iot-cmp-api-collection-1.0`](./collections/iot-cmp-api-collection-1.0) |

Import this collection into Bruno and use the requests available with your subscription.

## Getting Started

See the [Getting Started guide](./docs/GETTING_STARTED.md) to download the collection, install Bruno Desktop, configure an environment, authenticate with OAuth 2.0, configure a proxy if required, and send your first API requests.

## Security

Environment templates contain placeholder values only. Do not commit
or share client secrets, OAuth tokens, proxy credentials, or
fleet-specific information.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for collection updates.

## License

See [LICENSE.txt](../LICENSE.txt) at the repository root.

