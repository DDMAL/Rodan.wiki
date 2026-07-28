> ⚠️ **Superseded.** Rodan is no longer deployed with Docker Swarm / DockerHub / Fabric. Production now runs on **Kubernetes (k3s)** with images built and deployed by **GitHub Actions**. See:
> - Manifests & deploy runbook: **[k8s/README.md](https://github.com/DDMAL/Rodan/blob/develop/k8s/README.md)** (and the `k8s/` directory)
> - CI (build → GHCR → `kubectl set image`): **[.github/workflows/build-and-deploy.yml](https://github.com/DDMAL/Rodan/blob/develop/.github/workflows/build-and-deploy.yml)**

---

## Historical (pre-k3s, superseded — kept for reference)

# Steps to deploy Rodan on Production with Healthy Git Workflow
1. _Create a new branch from develop, move to the branch, and rename it to `release-<version>`_. e.g. `release-v7.7.7`. This is to not block the development process. So during the process of preparing a new release, pull requests that are not in the release plan can still be merged into the development branch.
2. On the release branch, update the `PROD_TAG` to the new version in Makefile.
3. _Update text related to version everywhere._ Run 
```
old_tag=<the version prior to the new release> make update_prod_version_tag
```
This will update the version in `production.yml` and `rodan-main/code/rodan/__init__.py`. e.g. to move from `v7.7.6` to `v7.7.7`, do `old_tag=v7.7.6 make update_prod_version_tag`

4. _Make a new commit on changes made in step 2._ Put the commit message in this way:
```
Release v7.7.7

- <new feature one>
- <new feature two>
- ...
- <bug fix one>
- <bug fix two>
```
Be sure to include _**ALL changes**_ in this release.

5. _Add a git tag._ Use 
```
git tag -fa v7.7.7
``` 
to add a git tag to the new commit. You'll be requested to put messages on the tag you just added. Just copy-paste the commit messages you wrote in step 2.

6. _Push the commit _**AND THE TAG**_ to github._
7. _Setup a build rule on Docker Hub._ Go to the docker hub, and set up a build rule to build on the release branch. Put the release branch name (`release-v7.7.7`) in `Source` and `placeholder` in `Docker Tag` and click `Save and Build`. If you've tagged and named the release branch correctly, images are built and tagged as `v7.7.7`.
![Screen Shot 2023-06-02 at 1 05 16 PM](https://github.com/DDMAL/Rodan/assets/25975988/994dddcd-96c2-400e-b526-a1aa09312c71)


8. _Make pull requests to merge the release branch into `master` and `develop`._ After docker finishes building and pushing images, make pull requests to merge the release branch into the master _**and develop**_ branches.
9. _Pull the updated master branch on production server._ Once the pull request is approved and the release branch is in the master branch, go to production and do `git pull` on the master branch to keep updated with github.
10. _Deploy rodan on production server._ Do a series of makefile operations to deploy the new rodan on production server.
```
make stop
make clean
make pull_prod
make deploy_production
```
*We might modify the `production.yml` so make sure you have a copy of the existing version on production and manually update the tag.
 
11. _Remove the release branch._ After the release branch is merged into _**BOTH**_ master and develop branches, delete the release branch. The release branch only exists when we're in the process of making a release. When a release is already on air, we remove the release branch.


