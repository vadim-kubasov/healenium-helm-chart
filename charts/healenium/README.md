# healenium

![Version: 1.5.0](https://img.shields.io/badge/Version-1.5.0-informational?style=flat-square) ![AppVersion: 1.0.0](https://img.shields.io/badge/AppVersion-1.0.0-informational?style=flat-square)

Healenium Helm chart for Kubernetes

## Source Code

* <https://github.com/politico/infra-healenium-helm>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| hlmappium.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]}}` | hlm appium containerSecurityContext |
| hlmappium.environment[0].name | string | `"REMOTE_ADB"` |  |
| hlmappium.environment[0].value | string | `"true"` |  |
| hlmappium.environment[1].name | string | `"REMOTE_ADB_POLLING_SEC"` |  |
| hlmappium.environment[1].value | string | `"60"` |  |
| hlmappium.image | string | `"appium/appium:v2.11.2-p0"` | hlm appium image configuration |
| hlmappium.livenessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":60,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm appium livenessProbe configuration |
| hlmappium.name | string | `"hlm-appium"` | default name of hlm appium |
| hlmappium.port | int | `4723` | hlm appium default port |
| hlmappium.priorityClassName | string | `""` | hlm appium priorityClassName |
| hlmappium.readinessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":60,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm appium readinessProbe configuration |
| hlmappium.resources | object | `{"limits":{"cpu":"150m","memory":"800Mi"},"requests":{"cpu":"50m","memory":"400Mi"}}` | hlm appium resources configuration |
| hlmappium.securityContext | object | `{"seccompProfile":{"type":"RuntimeDefault"}}` | hlm appium securityContext |
| hlmbackend.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]}}` | hlm backend containerSecurityContext |
| hlmbackend.environment.collect_metrics | bool | `true` | hlm backend collect_metrics can be `true` or `false` |
| hlmbackend.environment.find_elements_auto_healing | bool | `false` | hlm backend find_elements_auto_healing can be `true` or `false` |
| hlmbackend.environment.hlm_log_level | string | `"info"` | hlm backend hlm_log_level can be `info` or `debug` |
| hlmbackend.environment.java_opts | object | `{"Xms":"-Xms1024m","Xmx":"-Xmx2048m"}` | hlm backend java_opts configuration |
| hlmbackend.environment.key_selector_url | bool | `false` | hlm backend key_selector_url can be `true` or `false` |
| hlmbackend.image | string | `"healenium/hlm-backend:3.4.5"` | hlm backend image configuration |
| hlmbackend.livenessProbe | object | `{"enabled":true,"failureThreshold":5,"initialDelaySeconds":10,"periodSeconds":15,"successThreshold":1,"timeoutSeconds":10}` | hlm backend livenessProbe configuration |
| hlmbackend.name | string | `"hlm-backend"` | default name of hlm backend |
| hlmbackend.port | int | `7878` | hlm backend default port |
| hlmbackend.priorityClassName | string | `""` | hlm backend priorityClassName |
| hlmbackend.readinessProbe | object | `{"enabled":true,"failureThreshold":5,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm backend readinessProbe configuration |
| hlmbackend.resources | object | `{"limits":{"cpu":"1000m","memory":"2048Mi"},"requests":{"cpu":"200m","memory":"1024Mi"}}` | hlm backend resources configuration |
| hlmbackend.securityContext | object | `{"fsGroup":1001,"runAsGroup":1001,"runAsNonRoot":true,"runAsUser":1001,"seccompProfile":{"type":"RuntimeDefault"}}` | hlm backend securityContext |
| hlmnoderelay.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]}}` | hlm node relay containerSecurityContext |
| hlmnoderelay.environment[0].name | string | `"SE_EVENT_BUS_PUBLISH_PORT"` |  |
| hlmnoderelay.environment[0].value | string | `"4442"` |  |
| hlmnoderelay.environment[1].name | string | `"SE_EVENT_BUS_SUBSCRIBE_PORT"` |  |
| hlmnoderelay.environment[1].value | string | `"4443"` |  |
| hlmnoderelay.environment[2].name | string | `"SE_NODE_RELAY_STATUS_ENDPOINT"` |  |
| hlmnoderelay.environment[2].value | string | `"/status"` |  |
| hlmnoderelay.environment[3].name | string | `"SE_NODE_RELAY_MAX_SESSIONS"` |  |
| hlmnoderelay.environment[3].value | string | `"1"` |  |
| hlmnoderelay.environment[4].name | string | `"SE_NODE_RELAY_BROWSER_NAME"` |  |
| hlmnoderelay.environment[4].value | string | `"chrome"` |  |
| hlmnoderelay.environment[5].name | string | `"SE_NODE_RELAY_PLATFORM_NAME"` |  |
| hlmnoderelay.environment[5].value | string | `"android"` |  |
| hlmnoderelay.environment[6].name | string | `"SE_NODE_RELAY_PLATFORM_VERSION"` |  |
| hlmnoderelay.environment[6].value | string | `"12"` |  |
| hlmnoderelay.image | string | `"selenium/node-base:4.22.0"` | hlm node relay image configuration |
| hlmnoderelay.livenessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":50,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm node relay livenessProbe configuration |
| hlmnoderelay.name | string | `"hlm-node-relay"` | default name of hlm node relay |
| hlmnoderelay.port | int | `5555` | hlm node relay default port |
| hlmnoderelay.priorityClassName | string | `""` | hlm node relay priorityClassName |
| hlmnoderelay.readinessProbe | object | `{"failureThreshold":5,"initialDelaySeconds":50,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm node relay readinessProbe configuration |
| hlmnoderelay.resources | object | `{"limits":{"cpu":"150m","memory":"900Mi"},"requests":{"cpu":"50m","memory":"550Mi"}}` | hlm node relay resources configuration |
| hlmnoderelay.securityContext | object | `{"seccompProfile":{"type":"RuntimeDefault"}}` | hlm node relay securityContext |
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
| hlmproxy.image | string | `"healenium/hlm-proxy:2.0.0"` | hlm proxy image configuration |
| hlmproxy.livenessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm proxy livenessProbe configuration |
| hlmproxy.name | string | `"hlm-proxy"` | default name of hlm proxy imitator |
| hlmproxy.port | int | `8085` | hlm proxy default port |
| hlmproxy.priorityClassName | string | `""` | hlm proxy priorityClassName |
| hlmproxy.readinessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm proxy readinessProbe configuration |
| hlmproxy.resources | object | `{"limits":{"cpu":"1000m","memory":"2048Mi"},"requests":{"cpu":"200m","memory":"1024Mi"}}` | hlm proxy resources configuration |
| hlmproxy.securityContext | object | `{"fsGroup":1001,"runAsGroup":1001,"runAsNonRoot":true,"runAsUser":1001,"seccompProfile":{"type":"RuntimeDefault"}}` | hlm proxy securityContext |
| imitator.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["NET_RAW","ALL"]},"readOnlyRootFilesystem":true}` | hlm selector imitator containerSecurityContext |
| imitator.image | string | `"healenium/hlm-selector-imitator:1.4"` | hlm selector imitator image configuration |
| imitator.livenessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm selector imitator livenessProbe configuration |
| imitator.name | string | `"hlm-selector-imitator"` | default name of hlm selector imitator |
| imitator.port | int | `8000` | hlm selector imitator default port |
| imitator.priorityClassName | string | `""` | hlm selector imitator priorityClassName |
| imitator.readinessProbe | object | `{"failureThreshold":3,"initialDelaySeconds":10,"periodSeconds":30,"successThreshold":1,"timeoutSeconds":10}` | hlm selector imitator readinessProbe configuration |
| imitator.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"100m","memory":"256Mi"}}` | hlm selector imitator resources configuration |
| imitator.securityContext | object | `{"fsGroup":1001,"runAsGroup":1001,"runAsNonRoot":true,"runAsUser":1001,"seccompProfile":{"type":"RuntimeDefault"}}` | hlm selector imitator securityContext |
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
