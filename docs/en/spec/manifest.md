# lzc-manifest.yml Specification Document

## 1. Overview
`lzc-manifest.yml` defines runtime structure and deployment-related behavior for an application. This document describes its structure and each field.

Note: since LPK v2, static package metadata is stored in [package.yml](../../spec/package.md) (Chinese), including `package`, `version`, `name`, `description`, `locales`, `author`, `license`, `homepage`, `min_os_version`, and `unsupported_platforms`. `lzc-manifest.yml` keeps runtime-structure fields only.

## 2. Top-level Data Structure `ManifestConfig`

### 2.1 Basic Information {#basic-config}

| Field Name | Type | Description |
| ---- | ---- | ---- |
| `usage` | `string` | Application usage instructions. If not empty, it is rendered the first time each user opens the app |

### 2.2 Other Configurations
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `ext_config` | `ExtConfig` | Experimental properties, not publicly available yet |
| `application` | `ApplicationConfig` | lzcapp core service configuration |
| `services` | `map[string]ServiceConfig` | Traditional docker container related service configuration |


## 3. `IngressConfig` Configuration
### 3.1 Network Configuration
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `protocol` | `string` | Protocol type, supports `tcp` or `udp` |
| `port` | `int` | Target port number, if empty, uses the actual inbound port |
| `service` | `string` | Service container name, if empty, defaults to the special service `app` |
| `description` | `string` | Service description, for system components to render application services for administrators to review |
| `publish_port` | `string` | Allowed inbound port number, can be a specific port number or port range like `1000~50000` |
| `send_port_info` | `bool` | Send the actual inbound port as uint16 type in little endian to the target port before data forwarding |
| `yes_i_want_80_443`| `bool` | If true, allows forwarding 80,443 traffic to the application, at this time the traffic completely bypasses the system, so authentication, wake-up, etc. will not take effect|


## 4. `ApplicationConfig` Configuration
### 4.1 Basic Configuration
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `image` | `string` | Application image, if no special requirements, leave empty to use system default image (alpine3.21) |
| `subdomain` | `string` | Inbound subdomain for this application, application opens using this subdomain by default |
| `multi_instance` | `bool` | Whether to deploy in multi-instance form |
| `usb_accel` | `bool` | Mount related devices to `/dev/bus/usb` in all service containers |
| `gpu_accel` | `bool` | Mount related devices to `/dev/dri` in all service containers |
| `kvm_accel` | `bool` | Mount related devices to `/dev/kvm` and `/dev/vhost-net` in all service containers |
| `vt` | `bool` | Whether to enable a physical display VT for the lzcapp. Defaults to `false`. Enabling it requires the `vt.display` permission, and all services must use a runtime other than `sysbox-runc`. See [Physical Display Applications](../advanced-vt.md) |
| `depends_on` | `[]string` | Dependencies on other container services, only supports other services within this application, and enforces detection type as `healthly`, optional |

### 4.2 Functional Configuration
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `file_handler` | `FileHandlerConfig` | Declare file extensions supported by this application, so other applications can call this application when opening specific files |
| `entries` | `[]EntryConfig` | Application entry declaration, used to configure multiple entries' names and address information, see 4.3 |
| `routes` | `[]string` | Simplified HTTP related routing rules |
| `upstreams` | `[]UpstreamConfig` | Advanced version HTTP related routing rules, coexisting with routes |
| `public_path` | `[]string` | List of HTTP paths with independent authentication |
| `injects` | `[]InjectConfig` | Script injection configuration for specific paths (lzcinit) |
| `workdir` | `string` | Working directory when `app` container starts |
| `ingress` | `[]IngressConfig` | TCP/UDP service related |
| `environment` | `map[string]string \| []string` | Environment variables for `app` container, supports map or list format |
| `health_check` | `AppHealthCheckExt` | Health check for `app` container, only recommended to set `disable` field during development and debugging, not recommended to replace, otherwise the system's default injected automatic dependency detection logic will be lost |
| `oidc_redirect_path` | `string` | Valid OIDC redirect path, full domain will be automatically composed based on subdomain |
| `user` | `string` | User for running the `app` container. Syntax is compatible with Docker Compose `user`, and supports UID, UID:GID, username, or username:group |
| `run_as` | `string \| int` | Numeric UID/GID used by the `app` container, and enables owner mapping for persistent `/lzcapp` directories. See 4.5 |
| `disable_system_ca_injection` | `bool` | Defaults to `false`. Set to `true` to keep the certificate directory from the `app` container image. See [System Certificate Directory](#system-ca-injection) |

Note: `routes` trims the path prefix by default when forwarding. If you need to keep the prefix, use `upstreams` and set `disable_trim_location: true` (lzcos v1.3.9+).

### 4.3 Multiple Entry Configuration {#entries}

`entries` is used to declare multiple entries, the system can display multiple entries in the launcher.

| Field Name | Type | Description |
| ---- | ---- | ---- |
| `id` | `string` | Unique ID of the entry |
| `title` | `string` | Entry title |
| `path` | `string` | Entry path, usually starts with `/`. Supports passing query parameters |
| `prefix_domain` | `string` | Entry domain prefix, final domain is `<prefix>-<subdomain>.<rootdomain>` |

Entry title supports localization via `locales` with `entries.<entry_id>.title`.

### 4.4 Script Injection Configuration {#injects}

#### InjectConfig
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `id` | `string` | Unique ID of this inject config |
| `on` | `string` | Phase: `browser`/`request`/`response`, default `browser` |
| `prefix_domain` | `string` | Domain prefix filter, matches only `<prefix>-<subdomain>...` |
| `auth_required` | `bool` | Require valid `SAFE_UID`, default `true` |
| `when` | `[]string` | Match rules (OR), at least one; supports exact matching or suffix-`*` prefix matching |
| `unless` | `[]string` | Exclude rules (OR), optional; supports exact matching or suffix-`*` prefix matching |
| `do` | `string \| []InjectScriptConfig` | Script definition, supports short syntax and long syntax |

#### InjectScriptConfig
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `src` | `string` | Script source: `builtin://...`, `file:///...`, or inline script |
| `params` | `map[string]any` | Parameters passed to script |

For runtime behavior, phase model, and best practices, see: [Script Injection (injects)](../advanced-injects.md).

### 4.5 `run_as` Configuration {#run_as}

Note: `run_as` requires `lzcos v1.6.0+`.

`run_as` declares the numeric UID/GID used by the container main process, and lets the system map the owner of persistent directories under `/lzcapp` with the same identity.

Supported formats:

| Syntax | Meaning |
| ---- | ---- |
| `1000` | Use UID `1000`; GID is also `1000` |
| `"1000:1000"` | Use UID `1000` and GID `1000` |

Rules:

1. `run_as` accepts only numeric UID/GID values. Usernames or group names are not accepted.
2. `application.run_as` cannot be used together with `application.user`.
3. `services.<name>.run_as` cannot be used together with `user` or `setup_script` on the same service.
4. `application.run_as` only applies to the built-in `app` service. It does not automatically apply to other services under `services` that do not declare `run_as`.
5. Each service can declare its own `run_as`. If different services declare different UID/GID values, each service gets a persistent `/lzcapp` directory view that matches its own identity.
6. After `run_as` is used, `/lzcapp/document`, `/lzcapp/documents/<uid>`, `/lzcapp/var`, and `/lzcapp/cache` are exposed inside the container with owner values that match the declared UID/GID. New files created by that UID/GID inside the container keep the same owner semantics.
7. `/lzcapp/run` is a runtime directory. The system ensures that containers declaring `run_as` can still write to this directory.
8. If you continue to use the `user` field, only the container process user is changed; the persistent `/lzcapp` owner mapping described above is not enabled.

Example:

```yml
application:
  subdomain: demo
  run_as: "1000:1000"

services:
  worker:
    image: registry.lazycat.cloud/lzc/lzcapp:3.20.3
    run_as: "2000:2000"
```

### 4.6 System Certificate Directory {#system-ca-injection}

Starting in `v1.6.4`, the system mounts its `/etc/ssl/certs` directory read-only at the same path when it creates or recreates a container. `application.disable_system_ca_injection` applies to the `app` container. `services.<name>.disable_system_ca_injection` applies to the specified service container. Set the field to `true` on any container that needs the certificate directory from its image.

## 5. `HealthCheckConfig` Configuration
### 5.1 AppHealthCheckExt
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `test_url` | `string` | Only effective under application field. Extended detection method, directly provides an HTTP URL without relying on curl/wget and other command lines inside the container |
| `disable` | `bool` | Disable health check for this container |
| `start_period` | `string` | Startup wait period time, if not entering `healthly` state after exceeding this time range, will become `unhealthy` |
| `timeout` | `string` | If a single detection takes longer than `timeout`, the detection is considered failed |


### 5.2 HealthCheckConfig

| Field Name | Type | Description |
| ---- | ---- | ---- |
| `test` | `[]string` | What command to execute in the corresponding container for detection, such as: `["CMD", "curl", "-f", "http://localhost"]`
| `timeout` | `string` | If a single detection takes longer than `timeout`, this detection is considered failed |
| `interval` | `string` | Interval between each detection |
| `retries` | `int` | After how many consecutive detection failures, the entire container enters unhealthy state. Default value 1 |
| `start_period` | `string` | Startup wait period time, if not entering `healthly` state after exceeding this time range, will become `unhealthy` |
| `start_interval` | `string` | During the start_period time, how often to execute detection |
| `disable` | `bool` | Disable health check for this container |


## 6. `ExtConfig` Configuration {#ext_config}

| Field Name | Type | Description |
| ---- | ---- | ---- |
| `enable_document_access` | `bool` | If true, mounts user documents to `/lzcapp/documents` |
| `enable_media_access` | `bool` | If true, mounts media directory to /lzcapp/media |
| `enable_clientfs_access` | `bool` | If `true`, exposes authorized client device directories under `/lzcapp/clientfs` |
| `disable_grpc_web_on_root` | `bool` | If true, no longer hijacks application's grpc-web traffic. Needs to work with new version lzc-sdk so system's own grpc-web traffic can be forwarded normally|
| `default_prefix_domain` | string | Will adjust the [final domain](../advanced-secondary-domains) opened after clicking the application in the launcher, can write any string without `.` |
| `enable_bind_mime_globs` | `bool` | If true, bind system mime globs into `/usr/share/mime/globs2` inside the container |



## 7. `ServiceConfig` Configuration

### 7.1 Container Configuration {#container-config}

| Field Name | Type | Description |
| ---- | ---- | ---- |
| `image` | `string` | Docker image for the corresponding container |
| `environment` | `map[string]string \| []string` | Environment variables for the corresponding container, supports map or list format |
| `entrypoint` | `*string` | Entrypoint for the corresponding container, optional |
| `command` | `*string` | Command for the corresponding container, optional |
| `tmpfs` | `[]string` | Mount tmpfs volume, optional |
| `depends_on` | `[]string` | Dependencies on other container services (except the name app), only supports other services within this application, and enforces detection type as `healthly`, optional |
| `healthcheck` | `*HealthCheckConfig` | Health check strategy for the container, old version `health_check` has been deprecated |
| `user` | `*string` | UID or username for container operation, optional |
| `run_as` | `string \| int` | Numeric UID/GID used by the container, and enables owner mapping for persistent `/lzcapp` directories. See 4.5 |
| `disable_system_ca_injection` | `bool` | Defaults to `false`. Set to `true` to keep the certificate directory from this service's container image. See [System Certificate Directory](#system-ca-injection) |
| `cpu_shares` | `int64` | CPU shares |
| `cpus` | `float32` | Number of CPU cores |
| `mem_limit`| `string\|int` | Container's memory limit |
| `shm_size`| `string\|int` | /dev/shm/ size |
| `network_mode` | `string` | Network mode, currently only supports `host` or leave empty. If `host`, the container's network will be the host network space. In this mode, applications must pay attention to authentication when performing network listening, avoid listening on `0.0.0.0` unless necessary |
| `netadmin` | `bool` | If `true`, the container has `NET_ADMIN` permissions and can operate network-related system calls, please do not use unless necessary. If using this feature, please be careful not to disturb iptables related rules |
|`setup_script` | `*string` | Configuration script, script content will be executed with root permissions, then execute original entrypoint content according to OCI specification. This field conflicts with entrypoint and command fields, cannot be set simultaneously, optional |
| `binds` | `[]string` | lzcapp container rootfs will be lost after restart, only data under `/lzcapp/var`, `/lzcapp/cache` paths will be permanently retained. Therefore, other directories that need to be retained need to be bound under these two directories. This list only supports paths starting with `/lzcapp` |
| `runtime` | `string` | Specify OCI runtime. Supports `runc` and `sysbox-runc`. sysbox-runc has higher isolation and can run complete dockerd, systemd, etc. But does not support namespace sharing related features like network_mode=host|


## 8. `FileHandlerConfig` Configuration
### 8.1 File Processing Configuration
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `mime` | `[]string` | List of supported MIME types |
| `actions` | `map[string]string` | Action mapping |

## 9. `HandlersConfig` Configuration (Deprecated)

### 9.1 Handler Configuration (Deprecated)
`application.handlers` is deprecated. Use the `request` / `response` phases of `application.injects` for request and response handling logic.

| Field Name | Type | Description |
| ---- | ---- | ---- |
| `acl_handler` | `string` | Deprecated, ACL handler. Use `request inject` instead |
| `error_page_templates` | `map[string]string` | Deprecated, error page templates. Use `response inject` instead, optional |


## 10. `UpstreamConfig` Configuration
| Field Name | Type | Description |
| ---- | ---- | ---- |
| `location` | `string` | Path matched by entry |
| `disable_trim_location` | `bool` | When forwarding to `backend`, do not automatically remove the `location` prefix (lzcos v1.3.9+)|
| `domain_prefix` | `string` | Domain prefix matched by entry |
| `backend` | `string` | Upstream address, needs to be a valid url, supports three protocols: http, https, file |
| `use_backend_host` | `bool` | Defaults to `false` for explicit `application.upstreams` entries, preserving the incoming `Host` during routing. Set to `true` to use the `backend` URL's host. See [Host rewrite order](../advanced-route.md#host-rewrite-order) for legacy routes and request injection. |
| `backend_launch_command` | `string` | Automatically start the program in this field |
| `trim_url_suffix` | `string` | Automatically delete specified characters that the url may carry when requesting backend |
| `disable_backend_ssl_verify` | `bool` | Do not perform ssl security verification when requesting backend |
| `disable_auto_health_checking` | `bool` | Disable system automatic health checking generated for this entry |
| `disable_url_raw_path` | `bool` | If true, removes raw URL from HTTP header |
| `remove_this_request_headers` | `[]string` | Remove HTTP request headers in this list, such as "Origin", "Referer" |
| `fix_websocket_header` | `bool` | Automatically replace Sec-Websocket-xxx with Sec-WebSocket-xxx |
| `dump_http_headers_when_5xx` | `bool` | If HTTP upstream appears 5xx, dump the request |
| `dump_http_headers_when_paths` | `[]string` | If HTTP matches this path, dump the request |



## 11. Localization `I10nConfigItem` Application Configuration {#i18n}

`locales` enables multi-language metadata. For supported language keys, refer to the [BCP 47 standard](https://en.wikipedia.org/wiki/IETF_language_tag). Since LPK v2, `locales` is defined in `package.yml`, while its meaning stays unchanged.

| Field Name | Type | Description |
| ---- | ---- | ---- |
| `name` | `string` | Application name localization field |
| `description` | `string` | Application description localization field |
| `usage` | `string` | Application usage instructions localization field |
| `entries.<entry_id>.title` | `string` | Entry title localization field. `entry_id` must match `application.entries[].id` |

Note: Entry title can be localized via `locales` with `entries.<entry_id>.title`.

::: details Configuration Example
```yml
# package.yml
package: cloud.lazycat.app.netatalk
version: 0.0.1
name: Apple 时间机器备份
description: Netatalk 服务可用于 Apple 时间机器备份
author: Netatalk
locales:
  zh:
    name: "Apple 时间机器备份"
    description: "Netatalk 服务可用于 Apple 时间机器备份"
  zh_CN:
    name: "Apple 时间机器备份"
    description: "Netatalk 服务可用于 Apple 时间机器备份"
  en:
    name: "Time Machine Server"
    description: "Netatalk service can be used for Apple Time Machine backup"
  ja:
    name: "タイムマシンサーバー"
    description: "Netatalk サービスは Apple Time Machine のバックアップに使用できます"
```

```yml
# lzc-manifest.yml
application:
  subdomain: netatalk3
```
:::
