# healenium

![Version: 1.3.0](https://img.shields.io/badge/Version-1.3.0-informational?style=flat-square) ![AppVersion: 1.0.0](https://img.shields.io/badge/AppVersion-1.0.0-informational?style=flat-square)

Healenium Helm chart for Kubernetes

## Source Code

* <https://github.com/politico/infra-healenium-helm>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| hlmappium.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]}}` | hlm appium containerSecurityContext |
| hlmappium.environment.remote_adb_polling_sec | int | `60` | hlm appium remote_adb_polling_sec  |
| hlmappium.livenessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":60,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm appium livenessProbe configuration |
| hlmappium.name | string | `"hlm-appium"` | default name of hlm appium |
| hlmappium.port | int | `4723` | hlm appium default port |
| hlmappium.priorityClassName | string | `""` | hlm appium priorityClassName |
| hlmappium.readinessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":60,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm appium readinessProbe configuration |
| hlmappium.repository | string | `"appium/appium"` | hlm appium repository |
| hlmappium.resources | object | `{"limits":{"cpu":"150m","memory":"800Mi"},"requests":{"cpu":"50m","memory":"400Mi"}}` | hlm appium resources configuration |
| hlmappium.securityContext | object | `{"seccompProfile":{"type":"RuntimeDefault"}}` | hlm appium securityContext |
| hlmappium.tag | string | `"v2.11.1-p0"` | hlm appium repository tag |
| hlmbackend.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]}}` | hlm backend containerSecurityContext |
| hlmbackend.environment.collect_metrics | bool | `true` | hlm backend collect_metrics can be `true` or `false` |
| hlmbackend.environment.find_elements_auto_healing | bool | `false` | hlm backend find_elements_auto_healing can be `true` or `false` |
| hlmbackend.environment.hlm_log_level | string | `"info"` | hlm backend hlm_log_level can be `info` or `debug` |
| hlmbackend.environment.java_opts | object | `{"Xms":"-Xms1024m","Xmx":"-Xmx2048m"}` | hlm backend java_opts configuration |
| hlmbackend.environment.key_selector_url | bool | `false` | hlm backend key_selector_url can be `true` or `false` |
| hlmbackend.livenessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":10,"periodSeconds":15,"successThreshold":1,"timeoutSeconds":10}` | hlm backend livenessProbe configuration |
| hlmbackend.name | string | `"hlm-backend"` | default name of hlm backend |
| hlmbackend.port | int | `7878` | hlm backend default port |
| hlmbackend.priorityClassName | string | `""` | hlm backend priorityClassName |
| hlmbackend.readinessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm backend readinessProbe configuration |
| hlmbackend.repository | string | `"healenium/hlm-backend"` | hlm backend repository |
| hlmbackend.resources | object | `{"limits":{"cpu":"1000m","memory":"2048Mi"},"requests":{"cpu":"200m","memory":"1024Mi"}}` | hlm backend resources configuration |
| hlmbackend.securityContext | object | `{"fsGroup":1001,"runAsGroup":1001,"runAsNonRoot":true,"runAsUser":1001,"seccompProfile":{"type":"RuntimeDefault"}}` | hlm backend securityContext |
| hlmbackend.tag | string | `"3.4.5"` | hlm backend repository tag |
| hlmnoderelay.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]}}` | hlm node relay containerSecurityContext |
| hlmnoderelay.environment.maxSessions | int | `1` | hlm node relay maxSessions  |
| hlmnoderelay.environment.se_event_bus_publish_port | int | `4442` | hlm node relay default se_event_bus_publish_port  |
| hlmnoderelay.environment.se_event_bus_subscribe_port | int | `4443` | hlm node relay default se_event_bus_subscribe_port  |
| hlmnoderelay.environment.se_node_relay_browser_name | string | `"chrome"` | hlm node relay se_node_relay_browser_name |
| hlmnoderelay.environment.se_node_relay_platform_name | string | `"android"` | hlm node relay se_node_relay_platform_name |
| hlmnoderelay.environment.se_node_relay_platform_version | int | `12` | hlm node relay se_node_relay_platform_version |
| hlmnoderelay.environment.se_node_relay_status_endpoint | string | `"/status"` | hlm node relay default se_node_relay_status_endpoint  |
| hlmnoderelay.livenessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":50,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm node relay livenessProbe configuration |
| hlmnoderelay.name | string | `"hlm-node-relay"` | default name of hlm node relay |
| hlmnoderelay.port | int | `5555` | hlm node relay default port |
| hlmnoderelay.priorityClassName | string | `""` | hlm node relay priorityClassName |
| hlmnoderelay.readinessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":50,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm node relay readinessProbe configuration |
| hlmnoderelay.repository | string | `"selenium/node-base"` | hlm node relay repository |
| hlmnoderelay.resources | object | `{"limits":{"cpu":"150m","memory":"900Mi"},"requests":{"cpu":"50m","memory":"550Mi"}}` | hlm node relay resources configuration |
| hlmnoderelay.securityContext | object | `{"seccompProfile":{"type":"RuntimeDefault"}}` | hlm node relay securityContext |
| hlmnoderelay.tag | string | `"4.22.0"` | hlm node relay repository tag |
| hlmproxy.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]},"readOnlyRootFilesystem":true}` | hlm proxy containerSecurityContext |
| hlmproxy.enable | bool | `true` | if you use hlm-web for java tests set enable to false |
| hlmproxy.environment.appium_server_url | string | `"http://hlm-appium:4723/wd/hub"` | address to appium |
| hlmproxy.environment.hlm_log_level | string | `"info"` | hlm proxy hlm_log_level can be `info` or `debug` |
| hlmproxy.environment.selenium_host | string | `"selenium-hub"` | selenium host |
| hlmproxy.environment.selenium_https | bool | `false` | selenium protocol |
| hlmproxy.environment.selenium_port | int | `4444` | selenium port |
| hlmproxy.healing.healenabled | bool | `true` | hlm proxy healenabled can be `info` or `debug` |
| hlmproxy.healing.recoverytries | int | `1` | hlm proxy recoverytries |
| hlmproxy.healing.scorecap | float | `0.6` | hlm proxy scorecap |
| hlmproxy.livenessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm proxy livenessProbe configuration |
| hlmproxy.name | string | `"hlm-proxy"` | default name of hlm proxy imitator |
| hlmproxy.port | int | `8085` | hlm proxy default port |
| hlmproxy.priorityClassName | string | `""` | hlm proxy priorityClassName |
| hlmproxy.readinessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm proxy readinessProbe configuration |
| hlmproxy.repository | string | `"healenium/hlm-proxy"` | hlm proxy repository |
| hlmproxy.resources | object | `{"limits":{"cpu":"1000m","memory":"2048Mi"},"requests":{"cpu":"200m","memory":"1024Mi"}}` | hlm proxy resources configuration |
| hlmproxy.securityContext | object | `{"fsGroup":1001,"runAsGroup":1001,"runAsNonRoot":true,"runAsUser":1001,"seccompProfile":{"type":"RuntimeDefault"}}` | hlm proxy securityContext |
| hlmproxy.tag | string | `"2.0.0"` | hlm proxy repository tag |
| imitator.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]},"readOnlyRootFilesystem":true}` | hlm selector imitator containerSecurityContext |
| imitator.livenessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm selector imitator livenessProbe configuration |
| imitator.name | string | `"hlm-selector-imitator"` | default name of hlm selector imitator |
| imitator.port | int | `8000` | hlm selector imitator default port |
| imitator.priorityClassName | string | `""` | hlm selector imitator priorityClassName |
| imitator.readinessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm selector imitator readinessProbe configuration |
| imitator.repository | string | `"healenium/hlm-selector-imitator"` | hlm selector imitator repository |
| imitator.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"100m","memory":"256Mi"}}` | hlm selector imitator resources configuration |
| imitator.securityContext | object | `{"fsGroup":1001,"runAsGroup":1001,"runAsNonRoot":true,"runAsUser":1001,"seccompProfile":{"type":"RuntimeDefault"}}` | hlm selector imitator securityContext |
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
