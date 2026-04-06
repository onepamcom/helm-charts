# OnePAM Helm Charts

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Official Helm charts for deploying [OnePAM](https://onepam.com) components on Kubernetes.

## Usage

```bash
helm repo add onepam https://onepamcom.github.io/helm-charts
helm repo update
helm install onepam-gateway onepam/onepam-gateway
```

## Charts

| Chart | Description |
|-------|-------------|
| [onepam-gateway](charts/onepam-gateway) | OnePAM Zero Trust Access Gateway |

## Documentation

- [OnePAM Website](https://onepam.com)
- [Gateway Docs](https://onepam.com/docs/gateway)
