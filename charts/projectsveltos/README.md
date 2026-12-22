# projectsveltos

![Version: 1.19.1](https://img.shields.io/badge/Version-1.19.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: v1.19.0](https://img.shields.io/badge/AppVersion-v1.19.0-informational?style=flat-square)

Projectsveltos helm chart for Kubernetes

**Homepage:** <https://projectsveltos.github.io/helm-charts/>

## Maintainers

| Name | Email | URL |
| ---- | ------ | --- |
| Gianluca Mardente | <gianluca@projectsveltos.io> | <https://github.com/gianlucam76> |
| Jan-Otto Kröpke | <github@jkroepke.de> | <https://github.com/jkroepke> |

## Source Code

* <https://github.com/projectsveltos/>
* <https://github.com/projectsveltos/helm-charts>

## Requirements

Kubernetes: `>=1.25.0-0`

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| global.registry | string | `"docker.io"` |  |
| global.useDigest | bool | `false` |  |
| global.capiOnboardAnnotation | string | `""` |  |
| global.imagePullSecrets | list | `[]` |  |
| global.additionalLabels | object | `{}` |  |
| global.enableNatsWatcher | bool | `false` |  |
| global.serviceAccountAnnotations | object | `{}` |  |
| global.nodeSelector | object | `{}` | NodeSelector applied to every Deployment and Job of this chart. A component's own nodeSelector is merged over it (same key: the component wins). Agents deployed in managed clusters are not affected: use their patch ConfigMaps. |
| accessManager.enabled | bool | `true` |  |
| accessManager.annotations | object | `{}` |  |
| accessManager.labels | object | `{}` |  |
| accessManager.podLabels | object | `{}` |  |
| accessManager.podAnnotations | object | `{}` |  |
| accessManager.manager.args[0] | string | `"--diagnostics-address=:8443"` |  |
| accessManager.manager.args[1] | string | `"--v=5"` |  |
| accessManager.manager.extraArgs | object | `{}` |  |
| accessManager.manager.extraEnv | list | `[]` |  |
| accessManager.manager.extraVolumes | list | `[]` |  |
| accessManager.manager.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}` | The SecurityContext for the containers |
| accessManager.manager.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| accessManager.manager.image.repository | string | `"projectsveltos/access-manager"` | Docker image repository |
| accessManager.manager.image.tag | string | `"v1.19.0"` |  |
| accessManager.manager.image.digest | string | `"sha256:c01f30e8cebbacddc8e26a3ba55e56fe04a56ed14a53f22d57d8d120255d3d56"` |  |
| accessManager.manager.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resource requests and limits |
| accessManager.nodeSelector | object | `{}` |  |
| accessManager.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| accessManager.tolerations | list | `[]` |  |
| accessManager.serviceAccount.annotations | object | `{}` |  |
| addonController.annotations | object | `{}` |  |
| addonController.labels | object | `{}` |  |
| addonController.podLabels | object | `{}` |  |
| addonController.podAnnotations | object | `{}` |  |
| addonController.initialization.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| addonController.initialization.image.repository | string | `"projectsveltos/addon-controller"` | Docker image repository |
| addonController.initialization.image.tag | string | `"v1.19.1"` |  |
| addonController.initialization.image.digest | string | `"sha256:b9a43860a34054fd45359a7619017a5a0d40f96977efbd8b05d9cf124c498a1a"` |  |
| addonController.initialization.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resource requests and limits |
| addonController.controller.args[0] | string | `"--diagnostics-address=:8443"` |  |
| addonController.controller.args[1] | string | `"--report-mode=0"` |  |
| addonController.controller.args[2] | string | `"--shard-key="` |  |
| addonController.controller.args[3] | string | `"--v=5"` |  |
| addonController.controller.args[4] | string | `"--version=v1.19.0"` |  |
| addonController.controller.extraArgs | object | `{}` |  |
| addonController.controller.argsAgentMgmtCluster[0] | string | `"--diagnostics-address=:8443"` |  |
| addonController.controller.argsAgentMgmtCluster[1] | string | `"--report-mode=0"` |  |
| addonController.controller.argsAgentMgmtCluster[2] | string | `"--shard-key="` |  |
| addonController.controller.argsAgentMgmtCluster[3] | string | `"--v=5"` |  |
| addonController.controller.argsAgentMgmtCluster[4] | string | `"--version=v1.19.0"` |  |
| addonController.controller.argsAgentMgmtCluster[5] | string | `"--agent-in-mgmt-cluster=true"` |  |
| addonController.controller.extraArgsAgentMgmtCluster | object | `{}` |  |
| addonController.controller.extraEnv | list | `[]` |  |
| addonController.controller.extraVolumes | list | `[]` |  |
| addonController.controller.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| addonController.controller.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| addonController.controller.image.repository | string | `"projectsveltos/addon-controller"` | Docker image repository |
| addonController.controller.image.tag | string | `"v1.19.1"` |  |
| addonController.controller.image.digest | string | `"sha256:b9a43860a34054fd45359a7619017a5a0d40f96977efbd8b05d9cf124c498a1a"` |  |
| addonController.controller.resources | object | `{"requests":{"memory":"512Mi"}}` | Resource requests and limits |
| addonController.driftDetectionManagerPatchConfigMap.name | string | `"drift-detection-config"` |  |
| addonController.driftDetectionManagerPatchConfigMap.data | object | `{}` |  |
| addonController.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| addonController.ports[0].name | string | `"metrics"` |  |
| addonController.ports[0].port | int | `80` |  |
| addonController.ports[0].protocol | string | `"TCP"` |  |
| addonController.ports[0].targetPort | int | `8443` |  |
| addonController.nodeSelector | object | `{}` |  |
| addonController.tolerations | list | `[]` |  |
| addonController.serviceAccount.annotations | object | `{}` |  |
| addonController.rbac.impersonate | bool | `true` | Set to false to drop the impersonate verb from the addon-controller ClusterRole. The addon-controller impersonates a ServiceAccount only when deploying to the management cluster a ClusterProfile or Profile carrying the projectsveltos.io/serviceaccount-name and projectsveltos.io/serviceaccount-namespace labels (multi-tenancy). Keep it true if those labels are used. |
| addonController.type | string | `"ClusterIP"` |  |
| addonController.roleExtra.rules[0].apiGroups[0] | string | `""` |  |
| addonController.roleExtra.rules[0].resources | list | `["configmaps"]` | Resource requests and limits |
| addonController.roleExtra.rules[0].verbs[0] | string | `"get"` |  |
| addonController.roleExtra.rules[0].verbs[1] | string | `"list"` |  |
| addonController.roleExtra.rules[0].verbs[2] | string | `"create"` |  |
| addonController.roleExtra.rules[0].verbs[3] | string | `"update"` |  |
| addonController.clusterRoleExtra.rules | string | `nil` |  |
| addonController.serviceMonitor.additionalLabels | object | `{}` |  |
| classifierManager.annotations | object | `{}` |  |
| classifierManager.labels | object | `{}` |  |
| classifierManager.podLabels | object | `{}` |  |
| classifierManager.podAnnotations | object | `{}` |  |
| classifierManager.agentPatchConfigMap.name | string | `"sveltos-agent-config"` |  |
| classifierManager.agentPatchConfigMap.data | object | `{}` |  |
| classifierManager.agentPatchSveltosApplierConfigMap.name | string | `"sveltos-applier-config"` |  |
| classifierManager.agentPatchSveltosApplierConfigMap.data | object | `{}` |  |
| classifierManager.manager.args[0] | string | `"--diagnostics-address=:8443"` |  |
| classifierManager.manager.args[1] | string | `"--report-mode=0"` |  |
| classifierManager.manager.args[2] | string | `"--shard-key="` |  |
| classifierManager.manager.args[3] | string | `"--v=5"` |  |
| classifierManager.manager.args[4] | string | `"--version=v1.19.0"` |  |
| classifierManager.manager.extraArgs | object | `{}` |  |
| classifierManager.manager.argsAgentMgmtCluster[0] | string | `"--diagnostics-address=:8443"` |  |
| classifierManager.manager.argsAgentMgmtCluster[1] | string | `"--report-mode=0"` |  |
| classifierManager.manager.argsAgentMgmtCluster[2] | string | `"--shard-key="` |  |
| classifierManager.manager.argsAgentMgmtCluster[3] | string | `"--v=5"` |  |
| classifierManager.manager.argsAgentMgmtCluster[4] | string | `"--version=v1.19.0"` |  |
| classifierManager.manager.argsAgentMgmtCluster[5] | string | `"--agent-in-mgmt-cluster=true"` |  |
| classifierManager.manager.extraArgsAgentMgmtCluster | object | `{}` |  |
| classifierManager.manager.extraEnv | list | `[]` |  |
| classifierManager.manager.extraVolumes | list | `[]` |  |
| classifierManager.manager.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| classifierManager.manager.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| classifierManager.manager.image.repository | string | `"projectsveltos/classifier"` | Docker image repository |
| classifierManager.manager.image.tag | string | `"v1.19.0"` |  |
| classifierManager.manager.image.digest | string | `"sha256:a1b48a507a9e0a565257df7c256b769e1c026a5d7e62980ea6dcda2dae122344"` |  |
| classifierManager.manager.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"100m","memory":"128Mi"}}` | Resource requests and limits |
| classifierManager.nodeSelector | object | `{}` |  |
| classifierManager.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| classifierManager.ports[0].name | string | `"metrics"` |  |
| classifierManager.ports[0].port | int | `80` |  |
| classifierManager.ports[0].protocol | string | `"TCP"` |  |
| classifierManager.ports[0].targetPort | int | `8443` |  |
| classifierManager.tolerations | list | `[]` |  |
| classifierManager.serviceAccount.annotations | object | `{}` |  |
| classifierManager.type | string | `"ClusterIP"` |  |
| classifierManager.serviceMonitor.additionalLabels | object | `{}` |  |
| clusterInventory.enabled | bool | `false` |  |
| clusterInventory.annotations | object | `{}` |  |
| clusterInventory.labels | object | `{}` |  |
| clusterInventory.podLabels | object | `{}` |  |
| clusterInventory.podAnnotations | object | `{}` |  |
| clusterInventory.manager.args[0] | string | `"--diagnostics-address=:8443"` |  |
| clusterInventory.manager.args[1] | string | `"--v=5"` |  |
| clusterInventory.manager.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| clusterInventory.manager.image.repository | string | `"projectsveltos/clusterinventory-controller"` | Docker image repository |
| clusterInventory.manager.image.tag | string | `"v1.19.0"` |  |
| clusterInventory.manager.image.digest | string | `"sha256:9fc62940308f37c63551b90848cc85b0143b743b015b20fe7de1d26368346936"` |  |
| clusterInventory.manager.imagePullPolicy | string | `"IfNotPresent"` |  |
| clusterInventory.manager.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resource requests and limits |
| clusterInventory.nodeSelector | object | `{}` |  |
| clusterInventory.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| clusterInventory.tolerations | list | `[]` |  |
| clusterInventory.extraVolumes | list | `[]` |  |
| clusterInventory.serviceAccount.annotations | object | `{}` |  |
| driftDetectionManager.serviceAccount.annotations | object | `{}` |  |
| eventManager.annotations | object | `{}` |  |
| eventManager.labels | object | `{}` |  |
| eventManager.podLabels | object | `{}` |  |
| eventManager.podAnnotations | object | `{}` |  |
| eventManager.manager.args[0] | string | `"--diagnostics-address=:8443"` |  |
| eventManager.manager.args[1] | string | `"--shard-key="` |  |
| eventManager.manager.args[2] | string | `"--v=5"` |  |
| eventManager.manager.args[3] | string | `"--version=v1.19.0"` |  |
| eventManager.manager.extraArgs | object | `{}` |  |
| eventManager.manager.argsAgentMgmtCluster[0] | string | `"--diagnostics-address=:8443"` |  |
| eventManager.manager.argsAgentMgmtCluster[1] | string | `"--shard-key="` |  |
| eventManager.manager.argsAgentMgmtCluster[2] | string | `"--v=5"` |  |
| eventManager.manager.argsAgentMgmtCluster[3] | string | `"--version=v1.19.0"` |  |
| eventManager.manager.argsAgentMgmtCluster[4] | string | `"--agent-in-mgmt-cluster=true"` |  |
| eventManager.manager.extraArgsAgentMgmtCluster | object | `{}` |  |
| eventManager.manager.extraEnv | list | `[]` |  |
| eventManager.manager.extraVolumes | list | `[]` |  |
| eventManager.manager.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| eventManager.manager.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| eventManager.manager.image.repository | string | `"projectsveltos/event-manager"` | Docker image repository |
| eventManager.manager.image.tag | string | `"v1.19.0"` |  |
| eventManager.manager.image.digest | string | `"sha256:f7a6792ee28b4f326c25c2e7ef28fd4166059475e31f8d45d90cc7592d8e6ab1"` |  |
| eventManager.manager.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resource requests and limits |
| eventManager.nodeSelector | object | `{}` |  |
| eventManager.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| eventManager.ports[0].name | string | `"metrics"` |  |
| eventManager.ports[0].port | int | `80` |  |
| eventManager.ports[0].protocol | string | `"TCP"` |  |
| eventManager.ports[0].targetPort | int | `8443` |  |
| eventManager.tolerations | list | `[]` |  |
| eventManager.serviceAccount.annotations | object | `{}` |  |
| eventManager.rbac.impersonate | bool | `true` | Set to false to drop the impersonate verb on serviceaccounts from the event-manager ClusterRole. The event-manager impersonates a ServiceAccount only to read the resources referenced by an EventTrigger carrying the projectsveltos.io/serviceaccount-name and projectsveltos.io/serviceaccount-namespace labels (multi-tenancy). Keep it true if those labels are used. |
| eventManager.type | string | `"ClusterIP"` |  |
| eventManager.serviceMonitor.additionalLabels | object | `{}` |  |
| hcManager.annotations | object | `{}` |  |
| hcManager.labels | object | `{}` |  |
| hcManager.podLabels | object | `{}` |  |
| hcManager.podAnnotations | object | `{}` |  |
| hcManager.manager.args[0] | string | `"--diagnostics-address=:8443"` |  |
| hcManager.manager.args[1] | string | `"--shard-key="` |  |
| hcManager.manager.args[2] | string | `"--v=5"` |  |
| hcManager.manager.args[3] | string | `"--version=v1.19.0"` |  |
| hcManager.manager.extraArgs | object | `{}` |  |
| hcManager.manager.argsAgentMgmtCluster[0] | string | `"--diagnostics-address=:8443"` |  |
| hcManager.manager.argsAgentMgmtCluster[1] | string | `"--shard-key="` |  |
| hcManager.manager.argsAgentMgmtCluster[2] | string | `"--v=5"` |  |
| hcManager.manager.argsAgentMgmtCluster[3] | string | `"--version=v1.19.0"` |  |
| hcManager.manager.argsAgentMgmtCluster[4] | string | `"--agent-in-mgmt-cluster=true"` |  |
| hcManager.manager.extraArgsAgentMgmtCluster | object | `{}` |  |
| hcManager.manager.extraEnv | list | `[]` |  |
| hcManager.manager.extraVolumes | list | `[]` |  |
| hcManager.manager.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| hcManager.manager.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| hcManager.manager.image.repository | string | `"projectsveltos/healthcheck-manager"` | Docker image repository |
| hcManager.manager.image.tag | string | `"v1.19.0"` |  |
| hcManager.manager.image.digest | string | `"sha256:dfbf71e75995fd11794e63ad0e455c849d70aced1392062da69598b86f2f5c8e"` |  |
| hcManager.manager.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resource requests and limits |
| hcManager.nodeSelector | object | `{}` |  |
| hcManager.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| hcManager.tolerations | list | `[]` |  |
| hcManager.serviceAccount.annotations | object | `{}` |  |
| crdManager.serviceAccount.annotations."helm.sh/hook" | string | `"pre-upgrade,pre-rollback"` |  |
| crdManager.serviceAccount.annotations."helm.sh/hook-delete-policy" | string | `"hook-succeeded,before-hook-creation"` |  |
| crdManagerJob.enabled | bool | `true` |  |
| crdManagerJob.backoffLimit | int | `4` |  |
| crdManagerJob.crdManager.extraEnv | list | `[]` |  |
| crdManagerJob.crdManager.extraVolumes | list | `[]` |  |
| crdManagerJob.crdManager.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| crdManagerJob.crdManager.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| crdManagerJob.crdManager.image.repository | string | `"projectsveltos/crd-manager"` | Docker image repository |
| crdManagerJob.crdManager.image.tag | string | `"v1.19.0"` |  |
| crdManagerJob.crdManager.image.digest | string | `"sha256:2f84a73c9cb4c4d834f910f12791c46c4d3033614591b651430d2d7649ba8859"` |  |
| crdManagerJob.crdManager.imagePullPolicy | string | `"IfNotPresent"` |  |
| crdManagerJob.crdManager.nodeSelector | object | `{}` |  |
| crdManagerJob.crdManager.tolerations | list | `[]` |  |
| crdManagerJob.crdManager.resources | object | `{"requests":{"memory":"128Mi"}}` | Resource requests and limits |
| kubernetesClusterDomain | string | `"cluster.local"` |  |
| registerMgmtCluster.serviceAccount.annotations | object | `{}` |  |
| registerMgmtClusterJob.backoffLimit | int | `4` |  |
| registerMgmtClusterJob.cleanup.enabled | bool | `true` | Run a pre-delete hook Job, with the register-mgmt-cluster image, that deletes the default Classifier and waits for classifier-manager to release it. Helm does not own that Classifier: once classifier-manager is uninstalled nothing removes its finalizer, and deleting the Classifier CRD never completes. |
| registerMgmtClusterJob.cleanup.timeout | string | `"2m"` | How long the pre-delete hook waits for classifier-manager to release the default Classifier before removing its finalizer. Keep it below the Helm uninstall timeout. |
| registerMgmtClusterJob.registerMgmtCluster.args[0] | string | `"--labels="` |  |
| registerMgmtClusterJob.registerMgmtCluster.args[1] | string | `"--service-account-token=false"` |  |
| registerMgmtClusterJob.registerMgmtCluster.extraArgs | object | `{}` |  |
| registerMgmtClusterJob.registerMgmtCluster.extraEnv | list | `[]` |  |
| registerMgmtClusterJob.registerMgmtCluster.extraVolumes | list | `[]` |  |
| registerMgmtClusterJob.registerMgmtCluster.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| registerMgmtClusterJob.registerMgmtCluster.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| registerMgmtClusterJob.registerMgmtCluster.image.repository | string | `"projectsveltos/register-mgmt-cluster"` | Docker image repository |
| registerMgmtClusterJob.registerMgmtCluster.image.tag | string | `"v1.19.0"` |  |
| registerMgmtClusterJob.registerMgmtCluster.image.digest | string | `"sha256:07824741e3fc0bb712bbaabc11e13fbd8cd0888935cac0905555419b20dab72f"` |  |
| registerMgmtClusterJob.registerMgmtCluster.imagePullPolicy | string | `"IfNotPresent"` |  |
| registerMgmtClusterJob.registerMgmtCluster.nodeSelector | object | `{}` |  |
| registerMgmtClusterJob.registerMgmtCluster.tolerations | list | `[]` |  |
| registerMgmtClusterJob.registerMgmtCluster.resources | object | `{"requests":{"memory":"128Mi"}}` | Resource requests and limits |
| scManager.annotations | object | `{}` |  |
| scManager.labels | object | `{}` |  |
| scManager.podLabels | object | `{}` |  |
| scManager.podAnnotations | object | `{}` |  |
| scManager.manager.args[0] | string | `"--diagnostics-address=:8443"` |  |
| scManager.manager.args[1] | string | `"--shard-key="` |  |
| scManager.manager.args[2] | string | `"--v=5"` |  |
| scManager.manager.extraArgs | object | `{}` |  |
| scManager.manager.extraEnv | list | `[]` |  |
| scManager.manager.extraVolumes | list | `[]` |  |
| scManager.manager.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| scManager.manager.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| scManager.manager.image.repository | string | `"projectsveltos/sveltoscluster-manager"` | Docker image repository |
| scManager.manager.image.tag | string | `"v1.19.0"` |  |
| scManager.manager.image.digest | string | `"sha256:3fcb2af7dbd7af03bd77854dfae5a9f17111b3d272f306e0ebcd3682d6ae94cb"` |  |
| scManager.manager.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resource requests and limits |
| scManager.nodeSelector | object | `{}` |  |
| scManager.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| scManager.ports[0].name | string | `"metrics"` |  |
| scManager.ports[0].port | int | `80` |  |
| scManager.ports[0].protocol | string | `"TCP"` |  |
| scManager.ports[0].targetPort | int | `8443` |  |
| scManager.tolerations | list | `[]` |  |
| scManager.serviceAccount.annotations | object | `{}` |  |
| scManager.type | string | `"ClusterIP"` |  |
| scManager.serviceMonitor.additionalLabels | object | `{}` |  |
| shardController.enabled | bool | `true` |  |
| shardController.annotations | object | `{}` |  |
| shardController.labels | object | `{}` |  |
| shardController.podLabels | object | `{}` |  |
| shardController.podAnnotations | object | `{}` |  |
| shardController.shardComponentsConfigMap.name | string | `"shard-components-config"` |  |
| shardController.shardComponentsConfigMap.data | object | `{}` |  |
| shardController.extraEnv | list | `[]` |  |
| shardController.extraVolumes | list | `[]` |  |
| shardController.manager.args[0] | string | `"--diagnostics-address=:8443"` |  |
| shardController.manager.args[1] | string | `"--v=5"` |  |
| shardController.manager.args[2] | string | `"--report-mode=0"` |  |
| shardController.manager.extraArgs | object | `{}` |  |
| shardController.manager.argsAgentMgmtCluster[0] | string | `"--diagnostics-address=:8443"` |  |
| shardController.manager.argsAgentMgmtCluster[1] | string | `"--report-mode=0"` |  |
| shardController.manager.argsAgentMgmtCluster[2] | string | `"--agent-in-mgmt-cluster=true"` |  |
| shardController.manager.argsAgentMgmtCluster[3] | string | `"--v=5"` |  |
| shardController.manager.extraArgsAgentMgmtCluster | object | `{}` |  |
| shardController.manager.extraEnv | list | `[]` |  |
| shardController.manager.extraVolumes | list | `[]` |  |
| shardController.manager.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| shardController.manager.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| shardController.manager.image.repository | string | `"projectsveltos/shard-controller"` | Docker image repository |
| shardController.manager.image.tag | string | `"v1.19.0"` |  |
| shardController.manager.image.digest | string | `"sha256:9f98835d9b4a9da15211a49ef214414f98fd52091792906a04403902d1b7b593"` |  |
| shardController.manager.resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resource requests and limits |
| shardController.nodeSelector | object | `{}` |  |
| shardController.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| shardController.tolerations | list | `[]` |  |
| shardController.serviceAccount.annotations | object | `{}` |  |
| techsupportController.enabled | bool | `true` |  |
| techsupportController.annotations | object | `{}` |  |
| techsupportController.labels | object | `{}` |  |
| techsupportController.podLabels | object | `{}` |  |
| techsupportController.podAnnotations | object | `{}` |  |
| techsupportController.extraEnv | list | `[]` |  |
| techsupportController.extraVolumes | list | `[]` |  |
| techsupportController.controller.args[0] | string | `"--v=5"` |  |
| techsupportController.controller.extraArgs | object | `{}` |  |
| techsupportController.controller.extraEnv | list | `[]` |  |
| techsupportController.controller.extraVolumes | list | `[]` |  |
| techsupportController.controller.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| techsupportController.controller.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| techsupportController.controller.image.repository | string | `"projectsveltos/techsupport"` | Docker image repository |
| techsupportController.controller.image.tag | string | `"v1.19.0"` |  |
| techsupportController.controller.image.digest | string | `"sha256:f584caf794fec4fb67ba0fca38f94520253ff52dc8991950d3d8c0c3efdd596a"` |  |
| techsupportController.controller.resources | object | `{"limits":{"cpu":"500m","memory":"1024Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resource requests and limits |
| techsupportController.nodeSelector | object | `{}` |  |
| techsupportController.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| techsupportController.tolerations | list | `[]` |  |
| techsupportController.serviceAccount.annotations | object | `{}` |  |
| mcpServer.enabled | bool | `true` |  |
| mcpServer.annotations | object | `{}` |  |
| mcpServer.labels | object | `{}` |  |
| mcpServer.podLabels | object | `{}` |  |
| mcpServer.podAnnotations | object | `{}` |  |
| mcpServer.controller.args[0] | string | `"--v=5"` |  |
| mcpServer.controller.extraArgs | object | `{}` |  |
| mcpServer.controller.extraEnv | list | `[]` |  |
| mcpServer.controller.extraVolumes | list | `[]` |  |
| mcpServer.controller.containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the containers |
| mcpServer.controller.image.registry | string | `""` | The Docker registry. Defaults to global.registry if empty. |
| mcpServer.controller.image.repository | string | `"projectsveltos/mcp-server"` | Docker image repository |
| mcpServer.controller.image.tag | string | `"v1.19.0"` |  |
| mcpServer.controller.image.digest | string | `"sha256:675d1116fde6b87388177dd3b547692b44bb85bf2ee22ac3e4b6147552e0f60d"` |  |
| mcpServer.controller.resources | object | `{"limits":{"cpu":"500m","memory":"1024Mi"},"requests":{"cpu":"100m","memory":"128Mi"}}` | Resource requests and limits |
| mcpServer.nodeSelector | object | `{}` |  |
| mcpServer.podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | The SecurityContext for the pod |
| mcpServer.ports[0].name | string | `"metrics"` |  |
| mcpServer.ports[0].port | int | `80` |  |
| mcpServer.ports[0].protocol | string | `"TCP"` |  |
| mcpServer.ports[0].targetPort | int | `8080` |  |
| mcpServer.tolerations | list | `[]` |  |
| mcpServer.serviceAccount.annotations | object | `{}` |  |
| mcpServer.type | string | `"ClusterIP"` |  |
| sveltosAgentManager.serviceAccount.annotations | object | `{}` |  |
| prometheus.enabled | bool | `false` |  |
| prometheus.serviceMonitor.bearerTokenFile | string | `"/var/run/secrets/kubernetes.io/serviceaccount/token"` | File holding the bearer token used to scrape metrics. Ignored when authorization is set. |
| prometheus.serviceMonitor.authorization | object | `{}` | Authorization for the ServiceMonitor endpoints, used instead of bearerTokenFile when set. Needed by scrapers rejecting bearerTokenFile (for instance Grafana Alloy 1.19+). The referenced Secret must be in the release namespace. |
| prometheus.serviceMonitor.tlsConfig | object | `{"insecureSkipVerify":true}` | TLS configuration of the ServiceMonitor endpoints. The metrics endpoints use a self-signed certificate: set insecureSkipVerify to false (or null to drop it) and provide a CA (for instance ca.secret) to verify it. |
| agent.enabled | bool | `true` | Set to false to not deploy sveltos-agent. The classifier-manager, addon-controller and shard-controller are started with the disable-sveltos-agent flag set, and event-manager and healthcheck-manager are not deployed since they only work with sveltos-agent. Classifier, EventSource/EventTrigger, HealthCheck/ClusterHealthCheck and the reloader feature of ClusterProfile/Profile do not work. Turning it off does not remove a sveltos-agent that is already deployed. |
| agent.managementCluster | bool | `false` |  |
| telemetry.disabled | bool | `false` |  |
| defaultClassifier.annotations | object | `{}` |  |
| defaultClassifier.labels | object | `{}` |  |
| defaultDebuggingConfiguration.annotations | object | `{}` |  |
| defaultDebuggingConfiguration.labels | object | `{}` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.16.1](https://github.com/norwoodj/helm-docs/releases/v1.16.1)
