# healenium

![Version: 0.3.0](https://img.shields.io/badge/Version-0.3.0-informational?style=flat-square) ![AppVersion: 0.1.0](https://img.shields.io/badge/AppVersion-0.1.0-informational?style=flat-square)

Healenium Helm chart for Kubernetes

## Source Code

* <https://github.com/politico/infra-healenium-helm>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| hlmappium.environment.remote_adb_polling_sec | int | `60` |  |
| hlmappium.name | string | `"hlm-appium"` |  |
| hlmappium.port | int | `4723` |  |
| hlmappium.priorityClassName | string | `""` |  |
| hlmappium.repository | string | `"appium/appium"` |  |
| hlmappium.resources.limits.cpu | string | `"150m"` |  |
| hlmappium.resources.limits.memory | string | `"800Mi"` |  |
| hlmappium.resources.requests.cpu | string | `"50m"` |  |
| hlmappium.resources.requests.memory | string | `"400Mi"` |  |
| hlmappium.tag | string | `"v2.11.1-p0"` |  |
| hlmbackend.address | string | `"http://localhost:7878"` | address to hlm backend |
| hlmbackend.environment.collect_metrics | bool | `true` | hlm backend collect_metrics can be `true` or `false` |
| hlmbackend.environment.find_elements_auto_healing | bool | `false` | hlm backend find_elements_auto_healing can be `true` or `false` |
| hlmbackend.environment.hlm_log_level | string | `"info"` | hlm backend hlm_log_level can be `info` or `debug` |
| hlmbackend.environment.key_selector_url | bool | `false` | hlm backend key_selector_url can be `true` or `false` |
| hlmbackend.name | string | `"hlm-backend"` | default name of hlm backend |
| hlmbackend.port | int | `7878` | hlm backend default port |
| hlmbackend.priorityClassName | string | `""` | hlm backend priorityClassName |
| hlmbackend.repository | string | `"healenium/hlm-backend"` | hlm backend repository |
| hlmbackend.resources | object | `{"limits":{"cpu":"1000m","memory":"2048Mi"},"requests":{"cpu":"200m","memory":"1024Mi"}}` | hlm backend resources configuration |
| hlmbackend.tag | string | `"3.4.3"` | hlm backend repository tag |
| hlmnoderelay.environment.maxSessions | int | `1` |  |
| hlmnoderelay.environment.se_event_bus_host | string | `"selenium-hub"` |  |
| hlmnoderelay.environment.se_event_bus_publish_port | int | `4442` |  |
| hlmnoderelay.environment.se_event_bus_subscribe_port | int | `4443` |  |
| hlmnoderelay.environment.se_node_relay_browser_name | string | `"chrome"` |  |
| hlmnoderelay.environment.se_node_relay_platform_name | string | `"android"` |  |
| hlmnoderelay.environment.se_node_relay_platform_version | int | `12` |  |
| hlmnoderelay.environment.se_node_relay_status_endpoint | string | `"/status"` |  |
| hlmnoderelay.name | string | `"hlm-node-relay"` |  |
| hlmnoderelay.port | int | `5555` |  |
| hlmnoderelay.priorityClassName | string | `""` |  |
| hlmnoderelay.repository | string | `"selenium/node-base"` |  |
| hlmnoderelay.resources.limits.cpu | string | `"150m"` |  |
| hlmnoderelay.resources.limits.memory | string | `"900Mi"` |  |
| hlmnoderelay.resources.requests.cpu | string | `"50m"` |  |
| hlmnoderelay.resources.requests.memory | string | `"550Mi"` |  |
| hlmnoderelay.tag | string | `"4.22.0"` |  |
| hlmproxy.enable | bool | `true` | if you use hlm-web for java tests set enable to false |
| hlmproxy.environment.appium_server_url | string | `"http://host.docker.internal:4723/wd/hub"` | address to appium |
| hlmproxy.environment.hlm_log_level | string | `"info"` | hlm proxy hlm_log_level can be `info` or `debug` |
| hlmproxy.environment.selenium_server_url | string | `"http://selenium-hub.default.svc:4444"` | address to selenium |
| hlmproxy.healing.healenabled | bool | `true` | hlm proxy healenabled can be `info` or `debug` |
| hlmproxy.healing.recoverytries | int | `1` | hlm proxy recoverytries |
| hlmproxy.healing.scorecap | float | `0.6` | hlm proxy scorecap |
| hlmproxy.name | string | `"hlm-proxy"` | default name of hlm proxy imitator |
| hlmproxy.port | int | `8085` | hlm proxy default port |
| hlmproxy.priorityClassName | string | `""` | hlm proxy priorityClassName |
| hlmproxy.repository | string | `"healenium/hlm-proxy"` | hlm proxy repository |
| hlmproxy.resources | object | `{"limits":{"cpu":"1000m","memory":"2048Mi"},"requests":{"cpu":"200m","memory":"1024Mi"}}` | hlm proxy resources configuration |
| hlmproxy.tag | string | `"1.3.9"` | hlm proxy repository tag |
| imitator.name | string | `"hlm-selector-imitator"` | default name of hlm selector imitator |
| imitator.port | int | `8000` | hlm selector imitator default port |
| imitator.priorityClassName | string | `""` | hlm selector imitator priorityClassName |
| imitator.repository | string | `"healenium/hlm-selector-imitator"` | hlm selector imitator repository |
| imitator.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"100m","memory":"256Mi"}}` | hlm selector imitator resources configuration |
| imitator.tag | float | `1.3` | hlm selector imitator repository tag |
| ingress.enable | bool | `true` | enable ingress |
| ingress.hosts | list | `["healenium.k8s.com"]` | list of hosts to ingress |
| ingress.ingressClassName | string | `"nginx"` | Define ingressClassName |
| ingress.usedomainname | bool | `true` | if you have some domain name set ingress.usedomainname to true |
| postgresql.endpoint.address | string | `"db-postgresql.default.svc.cluster.local"` | postgresql endpoint |
| postgresql.endpoint.dbName | string | `"healenium"` | postgresql database name |
| postgresql.endpoint.password | string | `"YDk2nmNs4s9aCP6K"` | postgresql password |
| postgresql.endpoint.port | int | `5432` | postgresql port |
| postgresql.endpoint.schema | string | `"healenium"` | postgresql schema |
| postgresql.endpoint.user | string | `"healenium_user"` | postgresql user |
| postgresql.installdep.enable | bool | `false` | Install postgresql sub chart |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
