# Release Procedures

1. Ensure the `origin` remote is this repository.
1. Ensure `develop` branch has *all* the change commits for the the release you make.
1. Rebase `develop` branch on `main` to ensure future linear commit history: `git checkout --track origin/develop && git pull -r origin main`.
1. Run the maven to prepare the release: `git checkout --track origin/develop && mvn -Prelease release:clean release:prepare`.
1. Once this is complete, sync remote state so `develop` will be pointing to the latest snapshot release and the new release tag (not a GitHub release yet): `git checkout --track origin/develop && git push --follow-tags`
1. Release automation in GitHub Actions will the build the snapshot release and final release [in GitHub Actions](../../actions).
