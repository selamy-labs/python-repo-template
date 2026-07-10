# Python Repository Template System Context

This repository is a source template for public Python projects. GitHub creates
an independent repository from it; that new repository then owns its package
identity, implementation, releases, credentials, and runtime behavior.

```mermaid
flowchart LR
    maintainers["Template maintainers"]
    template["python-repo-template"]
    github["GitHub template creation"]
    consumer["Generated Python repository"]
    package["Renamed src-layout package"]
    tests["Project tests and coverage"]
    shared_ci["Shared Selamy Python CI"]
    users["Package or service consumers"]

    maintainers --> template
    template --> github
    github --> consumer
    consumer --> package
    consumer --> tests
    consumer --> shared_ci
    package --> users
    tests --> package
    shared_ci --> package
```

## Boundaries

- This repository owns the starter layout, example package, test scaffold,
  project metadata, contribution policy, and reusable-CI caller.
- GitHub copies the template once; generated repositories do not receive later
  template changes automatically.
- Each generated repository must replace the example identity and logic, keep
  its own architecture diagram current, and own its releases and operations.
- The shared CI workflow lints, tests, and enforces coverage. It does not publish
  or deploy the generated project.
