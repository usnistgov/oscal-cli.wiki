Run the build action locally

```
act "on: workflow_dispatch" -j build-artifacts --container-architecture linux/amd64
```

If `"on: workflow_dispatch"` is not present, ACT defaults to the `"on: push"` event. In the [build action](https://github.com/usnistgov/oscal-cli/blob/5cfe61c695f598f1b4240aa39313bade4397cbeb/.github/workflows/build.yml), there is one step (Initialize CodeQL) that fails because it requires a token. Based on how this action is written, this step is skipped during a `"on: workflow_dispatch"` event.

Refer to [this doc](https://github.com/usnistgov/dioptra/blob/bf6fba53c3bb6d1621e26d00e8a4d93f361ebd08/dev-kb/nektos-act/README.md) for more details on how to use Nektos-ACT to run GitHub actions locally.