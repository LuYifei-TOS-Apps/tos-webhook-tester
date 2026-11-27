# Webhook Tester on TOS privacy policy

The NAS administrator operates Webhook Tester and controls access, proxy configuration and Docker logs.

## Processing and storage

Active sessions can store HTTP methods, paths, headers, bodies, addresses and timestamps for captured requests. The package keeps this information in memory and uses no application data volume. It can appear in the app UI, browser storage or proxy logs depending on the client and deployment. Use synthetic payloads and leave out credentials and personal information.

## Sharing and external services

The app binds to NAS loopback. Clients that can access a test session can inspect its requests. Administrators control any proxy and any copies exported by clients. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

The administrator controls access and log retention. Session expiry and restarting the app clear the associated in-memory data. Clients manage any details they have copied or stored. Leave private session URLs and request content out of public packaging reports.
