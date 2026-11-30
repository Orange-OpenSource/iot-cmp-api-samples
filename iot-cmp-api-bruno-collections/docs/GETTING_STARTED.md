# Getting Started

← Back to the [IoT CMP API – Bruno Collection README](../README.md)

This guide explains how to install Bruno Desktop, configure an environment, authenticate with OAuth 2.0, and send requests using the IoT CMP Bruno collection.

A single collection covers both the **Standard** and **Advanced** offers. Access to each API depends on your subscription.

## Prerequisites

- An account on the Orange IoT Connectivity Management Platform (CMP) portal.
- A subscription to the appropriate **IoT - Connectivity Management**
  API offer and offer version on Orange Developer.

## 1. Install Bruno Desktop and Download the Collection

This guide is designed for use with the **Bruno Desktop application**.

### Install Bruno Desktop

Download and install Bruno Desktop from [usebruno.com/downloads](https://www.usebruno.com/downloads).

### Download the Collection

The same collection is used for Standard and Advanced subscriptions:

| Supported API Offers | Offer Version | Collection Folder |
|---|:---:|---|
| Standard and Advanced | `1.0` | `iot-cmp-api-collection-1.0` |

Choose one of the following methods.

#### Option 1 - Download Without Git

1. Open the [GitHub repository](https://github.com/Orange-OpenSource/iot-cmp-api-samples).
2. Click **Code → Download ZIP**.
3. Extract the downloaded archive to a local folder.

#### Option 2 - Clone with Git

If Git is installed on your machine, run:

```bash
git clone https://github.com/Orange-OpenSource/iot-cmp-api-samples.git
cd iot-cmp-api-samples
```

### Open the Collection in Bruno

1. Launch Bruno Desktop.
2. Click **Open Collection**.
3. Inside the extracted or cloned repository, select the following folder:

   ```text
   iot-cmp-api-bruno-collections/collections/iot-cmp-api-collection-1.0
   ```

For the list of APIs available with each offer, see
[API Availability](../README.md#api-availability).

Continue with [Configure an Environment in Bruno](#2-configure-an-environment-in-bruno).

## 2. Configure an Environment in Bruno

An environment stores the credentials and fleet-specific identifiers used by Bruno when sending requests.

### Get Your OAuth Credentials

The OAuth credentials used by the collection are available in your **IoT - Connectivity Management** API subscription on [Orange Developer](https://developer.orange.com/).

1. Sign in to [Orange Developer](https://developer.orange.com/).
2. Open your **IoT - Connectivity Management** API subscription.
3. In the subscription's **Credentials** section, copy the following values:
   - **Client ID**;
   - **Client Secret**.

> **Security note:** Keep the Client Secret confidential. Do not share or commit real credentials.

### Add Your Credentials to an Environment

The collection uses OAuth 2.0 Client Credentials authentication,
configured at the collection level. API requests inherit this
configuration, which references the `Client_ID` and `Client_Secret`
variables from the selected Bruno environment.

The **Auth → Get Token** POST request is provided as an example to
show how to retrieve an access token explicitly from the OAuth token
endpoint.

With **Automatically fetch token if not found** enabled, Bruno can
retrieve an access token when sending API requests. You do not need
to run the **Auth → Get Token** example request beforehand.

Configure an environment in Bruno Desktop to store the values required by the collection.

1. Open the collection in Bruno Desktop.
2. Click the **environment selector** in the top-right corner. It displays the selected environment or **No Environment**.
3. In the dropdown menu, under the **Collection** tab, click **Configure** at the bottom.
4. In the **Environments** editor, select an existing example environment, such as **fleet1 example** or **fleet2 example**, from the left sidebar. Alternatively, click **+** to create a new environment, for example `My Fleet - Test`.
5. Open the **Secrets** tab, next to **Variables**.
6. Enter your OAuth credentials in the **Value** column for the entries below. If you created a new environment, add these entries first.
7. Ensure the checkbox next to each entry is checked, then click **Save**.
8. Select the configured environment from the environment selector in the top-right corner before sending requests.

Configure the following entries in the **Secrets** tab, not the **Variables** tab:

| Secret | Description |
|---|---|
| `Client_ID` | OAuth 2.0 Client ID shown in the **Credentials** section of your IoT - Connectivity Management API subscription on Orange Developer. |
| `Client_Secret` | OAuth 2.0 Client Secret associated with the Client ID, shown in the same API subscription. |

Use these names exactly: the collection's OAuth configuration references `Client_ID` and `Client_Secret`.

The example environments declare these secrets without providing values.
Enter your own OAuth credentials in Bruno's **Secrets** tab before
requesting an access token.

If required, configure fleet-specific identifiers in the **Variables** tab.

> **Security:** Keep your Client Secret confidential. Do not share or commit real credentials.

### Test OAuth Token Retrieval

Before sending your first API request, verify that Bruno can retrieve
an access token using your configured credentials.

1. Select the environment containing your `Client_ID` and
   `Client_Secret`.
2. Open the collection settings by clicking the collection name.
3. Select the **Auth** tab.
4. Under **Settings**, enable **Automatically fetch token if not found**
   so Bruno can retrieve a token when none is available.
5. Click **Get Access Token**.
6. Confirm that Bruno displays the **Token fetched successfully!**
   notification.

This test uses the OAuth configuration defined at the collection level.
You do not need to run the **Auth → Get Token** example request.

The token lifetime is specified by the `expires_in` field in the OAuth
response: a value of `3600` means the token is valid for one hour.
Automatic token retrieval when no token is available does not, by itself,
guarantee automatic renewal after expiration.

If token retrieval fails, check your selected environment and OAuth
credentials. If you use a corporate proxy, see
[Corporate Proxy](#corporate-proxy).

> **Security:** Do not copy access tokens into shared files,
> screenshots, or version control.

## 3. Send Your First API Requests

Select a request that matches your use case and is available with your subscription.

> **Tip:** Start with a read-only request to verify your configuration before sending requests that modify resources.

> **Caution:** Some requests modify SIM status, groups, devices, or alarm
> configurations. Review the target fleet, identifiers, and request body
> before sending them. Use a test fleet where possible.

Before sending an API request, select the environment you configured
from the environment selector in the top-right corner of Bruno.

Some APIs, including **SLM** and **SIM Diagnosis**, use fleet-specific
identifiers in addition to OAuth credentials. Depending on the request,
configure the following entries in your environment's **Variables** tab:

| Variable | Description |
|---|---|
| `subscriptionId` | Identifier of a subscription in your IoT CMP fleet. |
| `simcardId` | Identifier of a SIM card in your IoT CMP fleet. |

Enter the required values in the **Value** column, ensure the checkbox
next to each variable is checked, and click **Save**.

If you do not know these identifiers, use an appropriate request in
**Connectivity Search** or **Connectivity Directory** to retrieve them using an ICCID, IMEI, MSISDN, or another supported identifier. Then add the returned values to your Bruno environment and click **Save**.

To send a request:

1. Select your configured environment.
2. Open the request you want to run.
3. Review the request parameters, body, and required environment variables.
4. Ensure that the required identifiers match the resources you intend to use.
5. Click **Send**.

## Security Notice

Bruno environments may contain credentials and fleet-specific values.

When configuring an environment with your own data, treat the following values as sensitive:

- `Client_ID`;
- `Client_Secret`;
- OAuth access tokens;
- Proxy credentials;
- Fleet-specific identifiers and data.

Do not commit or share environments containing real credentials or fleet-specific data.

## Troubleshooting

### API Access Restrictions

The collection includes requests for both Standard and Advanced offers, regardless of your subscription.

If a request returns an access error:

1. Check that you selected the correct environment.
2. Verify that the credentials belong to the intended IoT - Connectivity Management API subscription.
3. Check that the API and offer version are covered by your subscription.
4. For Standard subscriptions, do not use **Triggers and Alarms** or **SIM Diagnosis** requests, as these APIs require an Advanced subscription.

See [API Availability](../README.md#api-availability) for details.

### Corporate Proxy

If OAuth token retrieval or API requests fail from a corporate network, your organization may require an HTTP or HTTPS proxy to access the Orange IoT CMP API endpoints over the Internet.

If your organization already requires a proxy for Internet access, configure it in Bruno Desktop before sending requests.

To configure a proxy:

1. Open Bruno Desktop.
2. In the left sidebar, click the **Settings** icon (gear icon) near the bottom of the window.
   - Depending on your Bruno Desktop version, **Settings** may also be available from the application menu.
3. In the Settings window, select **Proxy** from the navigation menu.
4. Enable proxy configuration.
5. Enter the proxy hostname and port provided by your organization.
6. If required, enable proxy authentication and enter the proxy username and password.
7. Configure the bypass or **No Proxy** list for addresses that must not use the proxy.
8. Save or apply the configuration, if prompted.
9. Retry OAuth token retrieval or an API request.

> **Security note:** Proxy settings are configured locally in Bruno Desktop. Do not share proxy URLs, credentials, or internal network settings.

If the issue persists, contact your organization's network administrator and confirm:

- The proxy hostname and port;
- Whether proxy authentication is required;
- Whether the Orange IoT CMP API and OAuth endpoints must be explicitly allowed;
- Any required proxy bypass rules.
