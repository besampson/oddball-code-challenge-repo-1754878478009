# oddball-code-challenge-repo-1754878478009

# Coding Challenge

## Problem Description

Oddball is building a secure, automated CI/CD pipeline for a federal program that deploys containerized applications to AWS ECS. As a DevOps engineer, you need to create a tool that automates the verification and deployment steps of the pipeline, integrating with AWS and Kubernetes-like container orchestration concepts.

Your task is to build a CLI tool that:

- Parses a simplified CI/CD pipeline configuration file (YAML format).
- Validates the pipeline steps for security compliance based on federal guidelines (e.g., steps cannot run as root, must use approved images).
- Simulates deployment by verifying container images and generating deployment manifests.
- Provides a summary report indicating which steps passed or failed compliance checks.

This tool will help the team identify potential security and compliance issues early in the deployment process and automate enforcement of best practices.

## Requirements

- Parse a YAML pipeline configuration that contains jobs, steps, container images, and security context.
- Validate each job step:
  - Containers must not run as root.
  - Container images must be from an approved registry (e.g., `registry.fed.us`).
  - Each step must specify resource limits (CPU, Memory).
- Simulate deployment by generating a JSON manifest describing the deployment plan.
- Produce a compliance report listing all compliance violations per step.
- The tool should be extensible to add more compliance rules.
- Use a modular design separating parsing, validation, and report generation.
- Write unit tests for core components.

## Technical Specifications

- Language: Python 3.8+  
- Input: A YAML file describing the pipeline. Example structure:
  ```yaml
  pipeline:
    jobs:
      - name: build
        steps:
          - name: compile
            image: registry.fed.us/build-tools:1.0
            run_as_root: false
            resources:
              cpu: 500m
              memory: 256Mi
          - name: test
            image: registry.docker.io/test-runner:latest
            run_as_root: true
            resources:
              cpu: 250m
              memory: 128Mi
      - name: deploy
        steps:
          - name: deploy-to-ecs
            image: registry.fed.us/deployer:2.1
            run_as_root: false
            resources:
              cpu: 1000m
              memory: 512Mi
  ```
- Output:
  - JSON manifest describing deployment steps with validated images and resource assignments.
  - Compliance report (console output) listing violations like running as root, disallowed images, missing resources.
- Starter files will be provided with intentional bugs and missing logic for you to fix and complete.

## Evaluation Criteria

- Correctness: Does the tool correctly parse, validate, and report compliance?
- Code quality: Clear, modular, and maintainable code.
- Error handling: Graceful handling of missing or malformed inputs.
- Testing: Adequate unit tests covering key logic.
- Documentation: Clear README and inline comments.
- Security mindset: Proper enforcement of federal compliance constraints.

## Submission Instructions

- Fork this repository and commit your solution in the provided starter files.
- Include a brief README describing your approach and usage instructions.
- Run all tests before submission.
- Submit a pull request or zip your repo and send it to the hiring team email.

---

# Starter Files

### `pipeline_parser.py`

```python
import yaml

def parse_pipeline(file_path):
    """
    Parses the YAML pipeline file and returns a Python dict.

    Args:
        file_path (str): Path to the YAML file.

    Returns:
        dict: Parsed pipeline data.
    """
    with open(file_path, 'r') as f:
        try:
            data = yaml.load(f, Loader=yaml.Loader)  # BUG: Use SafeLoader instead of Loader for security
            return data
        except yaml.YAMLError as e:
            print(f"Error parsing YAML: {e}")
            return None
```

---

### `compliance_checker.py`

```python
APPROVED_REGISTRY_PREFIX = "registry.fed.us"

def check_run_as_root(step):
    # BUG: Incorrectly allowing run_as_root True instead of disallowing
    return step.get("run_as_root", False) == True

def check_image_registry(step):
    image = step.get("image", "")
    # BUG: Only checks if image starts exactly with approved prefix, ignoring registry tags
    return image.startswith(APPROVED_REGISTRY_PREFIX)

def check_resources(step):
    resources = step.get("resources", {})
    # BUG: Does not check if both cpu and memory are specified and non-zero
    return "cpu" in resources or "memory" in resources

def validate_step(step):
    violations = []
    if check_run_as_root(step):
        violations.append("Step runs as root")
    if