
# Kubernetes API Lifecycle Management

## Overview

This project implements a strategy to detect deprecated and removed Kubernetes APIs before they cause compatibility issues during Kubernetes upgrades.

It uses **Pluto** to analyze Kubernetes manifests and integrates the checks into a GitLab CI/CD pipeline to identify API lifecycle issues before changes are merged.

The goal is to reduce upgrade risks, improve Kubernetes compatibility, and encourage proactive API migration.

## Objectives

- Detect deprecated Kubernetes APIs.
- Identify APIs removed from the target Kubernetes version.
- Integrate API lifecycle checks into GitLab CI/CD.
- Prevent manifests using removed APIs from being integrated.
- Generate analysis reports.
- Provide local validation before pushing changes.
- Document API migration and audit practices.

## Technologies

- Kubernetes / K3s
- Pluto `5.24.5`
- GitLab CI/CD
- Bash
- YAML

## Project Structure

```text
.
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
├── tests/
│   ├── deprecated/
│   ├── migrated/
│   ├── multiple/
│   └── warnings/
├── docs/
│   ├── API-LIFECYCLE-POLICY.md
│   ├── KUBERNETES-COMPATIBILITY-MATRIX.md
│   └── API-AUDIT-SCHEDULE.md
├── .gitlab-ci.yml
├── check-api-lifecycle.sh
└── README.md
```

## How It Works

The project uses Pluto to scan Kubernetes YAML manifests against a target Kubernetes version.

The validation is integrated into a GitLab CI/CD pipeline and runs during Merge Requests and on the default branch according to the pipeline rules.

### Validation Results

| Status | Description | Pipeline |
|---|---|---|
| PASS | No deprecated or removed APIs detected | Successful |
| WARN | Deprecated API detected | Successful with warning |
| FAIL | Removed API detected | Failed |
| ERROR | Validation or execution error | Failed |

## CI/CD Integration

The GitLab pipeline performs the following operations:

1. Scan Kubernetes manifests using Pluto.
2. Detect deprecated and removed APIs.
3. Classify the validation result.
4. Generate a JSON report.
5. Store the report as a GitLab artifact for 30 days.
6. Fail the pipeline when removed APIs are detected or a technical error occurs.

## Target Kubernetes Version

The current laboratory validation target is:

- Kubernetes: `v1.37.2`
- Pluto: `5.24.5`

The target version can be adjusted according to the Kubernetes upgrade being prepared.

## Local Validation

API lifecycle checks can also be performed locally using the provided script.

```bash
chmod +x check-api-lifecycle.sh
./check-api-lifecycle.sh
```

The script allows developers to validate manifests before pushing changes to GitLab.

## Test Scenarios

Three scenarios were used to validate the implementation:

### PASS

Manifests using compatible Kubernetes APIs.

Expected result: `PASS`

### WARN

Manifests using deprecated but not yet removed APIs.

Expected result: `WARN`

### FAIL

Manifests using APIs removed from the target Kubernetes version.

Expected result: `FAIL`

## Documentation

Additional documentation is available in the `docs/` directory:

- **API-LIFECYCLE-POLICY.md**: API migration policy, process and responsibilities.
- **KUBERNETES-COMPATIBILITY-MATRIX.md**: Kubernetes version compatibility reference.
- **API-AUDIT-SCHEDULE.md**: Audit schedule and recommended validation practices.

## Limitations

The current implementation analyzes Kubernetes manifest files stored in the repository.

It does not yet provide a complete audit of resources actively used by a running cluster. A cluster-level audit can be added as a complementary step before Kubernetes upgrades, using live resource inspection, API Server metrics and audit logs.

## Future Improvements

- Perform direct audits of live Kubernetes clusters before upgrades.
- Integrate API Server deprecated API metrics.
- Analyze API usage through Kubernetes audit logs.
- Extend compatibility checks to multiple Kubernetes environments.
- Automate pre-upgrade validation.

## Conclusion

This project provides an automated mechanism to detect deprecated and removed Kubernetes APIs before integration.

By combining Pluto, GitLab CI/CD, local validation and documentation, it helps reduce Kubernetes upgrade risks and improves API lifecycle management.
```
