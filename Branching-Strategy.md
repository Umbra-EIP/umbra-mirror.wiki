# Branching Strategy

## Branch Structure 🌳

### 1. **main**

* Always stable

* Only merge when CI passes

* Used for final results, demos, and releases

* No direct pushes

### 2. **dev**

* All feature branches merge here first

* CI must pass before merging

### 3. **feature/***

* Used for implementing new parts of the project.

_Examples_:

> `feature/eeg-preprocessing`
> `feature/emg-preprocessing`
> `feature/fusion-model`
> `feature/training-loop`
> `feature/smoke-test`



_Rules:_

* Branch from dev

* Merge via Pull Request

* Delete after merging

### 4. **hotfix**/* branches

* Used only when main is broken.

_Examples:_

`hotfix/ci-failure`
`hotfix/fix-import-error`

## 🔀 Daily Workflow

*  Pull latest **dev**

*  Create a new feature branch

_Example_:

`git checkout -b feature/eeg-preprocessing`




*  Make changes locally & commit frequently



*  Push & Open a Pull Request into dev

*  Wait for CI to pass

*  Request review

*  Merge

*  Delete branch