# Onboarding New Developers for Project Maintenance

- [ ] Create a new GitHub account or provide the account to a current maintainer
- [ ] Review and sign the [NIST GitHub Rules of Behavior form](https://odiwiki.nist.gov/pub/ODI/GitHub/GHROB.pdf) to join the [the usnistgov organization on GitHub](https://github.com/orgs/usnistgov).
- [ ] Follow the instructions in the form and submit it to [the correct point of contact](https://pages.nist.gov/opensource/about/#joining-the-organization).
- [ ] Request a current maintainer add the GitHub account to the [itl-oscal-admins team](https://github.com/orgs/usnistgov/teams/itl-oscal-admins) in the usnistgov organization in GitHub.
- [ ] Create a new account on [issues.sonatype.org](https://issues.sonatype.org/secure/Signup!default.jspa).
- [ ] Request a current maintainer endorse a ticket you create to added to the correct group for this package namespace. (Example: [OSSRH-88618](https://issues.sonatype.org/browse/OSSRH-88618)).
- [ ] Review [README.md](..) for how to proceed.

# Release Procedures

- [ ] Rebase `develop` branch on `main` to ensure future linear commit history: `git remote set-url origin git@github.com:usnistgov/oscal-cli.git && pushd oscal-cli && git checkout --track origin/develop && git pull -r origin main`.
- [ ] Run the maven to prepare the release: `git remote set-url origin git@github.com:usnistgov/oscal-cli.git && pushd oscal-cli && git checkout --track origin/develop && mvn release:clean release:prepare`.
- [ ] Once this is complete, sync remote state so `develop` will be pointing to the latest snapshot release and the new release tag (not a GitHub release yet): `git checkout develop && git push --follow-tags`
- [ ] Once the tagged version is completed for the associated release, merge the tag and release prep into `main` branch to finish the release: `git remote set-url origin git@github.com:usnistgov/oscal-cli.git && pushd oscal-cli && git checkout --track origin/main && git merge --ff-only v0x.y.z && git push origin HEAD`.
- [ ] Release automation in GitHub Actions will the build the snapshot release and final release [in GitHub Actions](../actions).
- [ ] Once complete review the appropriate release in Sonatype OSS repository and close it to prepare for promotion. <br/>![image](https://user-images.githubusercontent.com/94922603/232608882-0a8c516d-da38-4d7e-8667-5f310ae3dec8.png)<br/>
- [ ] Once steps complete, promote the closed release with the release action. <br/>![image](https://user-images.githubusercontent.com/94922603/232609118-7f86039e-a1d9-4904-aacf-507e5d2b136e.png)<br/>
- [ ] Go to [the releases section and create the release notes](../releases) based on the new `0x.y.z` tag.
- [ ] Ensure `develop` branch is based off `main` for linear commits on future releases: `git checkout develop && git pull -r origin main`.
- [ ] Communicate release to the community
    - [ ] Coordinate with [the outreach director](https://github.com/usnistgov/OSCAL/wiki/Team-Roles-and-Tasks#outreach-director) to take the release notes and publish them to the OSCAL Lobby community channel [in Gitter](https://app.gitter.im/#/room/#usnistgov-OSCAL_Lobby:gitter.im).
    - [ ] Coordinate with [the outreach director](https://github.com/usnistgov/OSCAL/wiki/Team-Roles-and-Tasks#outreach-director) to take the release notes and publish them to oscal-dev@list.nist.gov and oscal-updates@list.nist.gov.
    - [ ] Update the news page with a PR to the [news page on the content site](https://github.com/usnistgov/OSCAL-Pages/blob/main/src/content/about/news/_index.md) and publish it. [usnistgov/OSCAL-Pages#52](https://github.com/usnistgov/OSCAL-Pages/pull/52) is a good example PR.

# Release Rollback Procedures

Sometimes a release doesn't go as planned or a change must be made before a release if finalized. In GitHub and our usage, a release must be associated with a tag, so we must delete the tag, remove commits, and re-release with the above in emergency situations.

- [ ] Update the development environment on the target branch, likely `develop`: `git remote set-url origin git@github.com:usnistgov/oscal-cli.git && git clone git@github.com:usnistgov/oscal-cli.git && pushd oscal-cli && git fetch --tags && git checkout --track origin/develop`
- [ ] Delete a pre-existing tag for the release to be rolled back: `git remote set-url origin git@github.com:usnistgov/oscal-cli.git && git tag --delete vX.Y.Z && git push --delete origin vX.Y.Z`
- [ ] If necessary and you have made invalid commits with the Maven plugins that begin with `[maven` determine how many commits you must remove from the target branch to rollback the release. You will use this in the next step. Count the number of commits before, not including the commit you want to keep. That will be `N` below.
- [ ] Remove commits from target branch, likely `develop`: `git remote set-url origin git@github.com:usnistgov/oscal-cli.git && git checkout develop && git reset --hard origin/develop && git reset --hard HEAD~N # N is the number commits before the commit you keep, do not include it && git push origin HEAD -f`
- Re-run release procedures.