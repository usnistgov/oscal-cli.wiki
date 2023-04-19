# Onboarding New Developers for Project Maintenance

- [ ] Create a new GitHub account or provide the account to a current maintainer
- [ ] Review and sign the [NIST GitHub Rules of Behavior form](https://odiwiki.nist.gov/pub/ODI/GitHub/GHROB.pdf) to join the [the usnistgov organization on GitHub](https://github.com/orgs/usnistgov).
- [ ] Follow the instructions in the form and submit it to [the correct point of contact](https://pages.nist.gov/opensource/about/#joining-the-organization).
- [ ] Request a current maintainer add the GitHub account to the [itl-oscal-admins team](https://github.com/orgs/usnistgov/teams/itl-oscal-admins) in the usnistgov organization in GitHub.
- [ ] Create a new account on [issues.sonatype.org](https://issues.sonatype.org/secure/Signup!default.jspa).
- [ ] Request a current maintainer endorse a ticket you create to added to the correct group for this package namespace. (Example: [OSSRH-88618](https://issues.sonatype.org/browse/OSSRH-88618)).
- [ ] Review [README.md](../README.md) for how to proceed.

# Release Procedures

- [ ] Ensure the `origin` remote is [this repository](..), not a fork.
- [ ] Ensure `develop` branch has *all* the change commits for the the release you make.
- [ ] Rebase `develop` branch on `main` to ensure future linear commit history: `git develop && git pull -r origin main`.
- [ ] Run the maven to prepare the release: `git checkout develop && mvn -Prelease release:clean release:prepare`.
- [ ] Once this is complete, sync remote state so `develop` will be pointing to the latest snapshot release and the new release tag (not a GitHub release yet): `git checkout develop && git push --follow-tags`
- [ ] Once the tagged version is completed for the associated release, merge the tag and release prep into `main` branch to finish the release: `git checkout main && git merge --ff-only v0x.y.z && git push origin HEAD`.
- [ ] Release automation in GitHub Actions will the build the snapshot release and final release [in GitHub Actions](../actions).
- [ ] Once complete review the appropriate release in Sonatype OSS repository and close it to prepare for promotion. <br/>![image](https://user-images.githubusercontent.com/94922603/232608882-0a8c516d-da38-4d7e-8667-5f310ae3dec8.png)<br/>
- [ ] Once steps complete, promote the closed release with the release action. <br/>![image](https://user-images.githubusercontent.com/94922603/232609118-7f86039e-a1d9-4904-aacf-507e5d2b136e.png)<br/>
- [ ] Go to [the releases section and create the release notes](../releases) based on the new `0x.y.z` tag.
- [ ] Ensure `develop` branch is based off `main` for linear commits on future releases: `git checkout develop && git pull -r origin main`.