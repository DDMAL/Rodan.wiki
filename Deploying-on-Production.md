When staging is totally stable and it is time to make a new production release of Rodan-docker, this is the procedure to use. Setup for a production server is otherwise identical to that for the staging server.

## Production

When you would like to store the current state of the `develop` branch in the Production server, add a tag to the last commit done on develop (be sure to use [Semantic Versioning](https://semver.org/)) and then open a pull request to merge it into the `master` branch. If there has been a change to Rodan, make a new tagged commit in its repository on the develop branch as well. **The `master` branch should _always_ contain the last tagged version of the `develop` branch.** 

The nightly builds are usually available in Docker Hub under the tag "Nightly," and these images are overwritten every night. Whenever a tag is added to the latest commit, the build will proceed as normal, but it will be tagged in Docker Hub with the name of that build, and those built images will not be overwritten. The day after you place a tag on the develop branch and merge it into the master branch:

- `ssh` into the Rodan production VM and navigate to the folder where rodan-docker is located
- Run `git pull` to pull changes from the `master` branch
- Run `tag1={rodan-docker version} tag2={rodan version} make update`, where `rodan-docker version` is the tag you just made for rodan-docker and `rodan version` is the tag of the release of Rodan you want to include.
- e.g. `tag1=v1.5.0rc0 tag2=v1.3.1 make update`.

This will pull the properly-tagged images from Docker Hub. You can continue adding commits to the develop branch of both the `rodan-docker` and `rodan` repositories, and they will continue to be built as `nightly` without affecting this install.

You can deploy these images using

```bash
make deploy_production
```


