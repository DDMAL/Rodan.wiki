This repository uses the Git submodules mechanism to include all the libraries needed to set up Rodan. Git submodules are essentially pointers to other Git repositories, and are specified in the `.gitmodules` file.

Clone this repository onto your local machine (for local development). Production is deployed from prebuilt images to a k3s cluster — see [k8s/README.md](https://github.com/DDMAL/Rodan/blob/develop/k8s/README.md); you no longer git-clone Rodan onto a production server.

```shell
git clone https://github.com/DDMAL/Rodan.git
```

Cloning the submodules is necessary if you wish to build the Docker images or develop Rodan locally. When using graphical Git clients such as GitHub Desktop or SourceTree, the submodules are usually automatically cloned for you. When cloning on the command line, run the following command after `git clone` to clone the submodules as well:

```shell
git submodule update --init
```

The Rodan images are **public on the GitHub Container Registry** (`ghcr.io/ddmal/*`), so you do **not** need to `docker login` or any DockerHub credentials.

The images are pulled automatically the first time you bring the stack up:

- **Local development:** see **[Working on Rodan](Working-on-Rodan)** — `make run` sets `DOCKER_TAG=nightly` and runs `docker compose up`, which pulls any missing images.
- **Production:** see **[k8s/README.md](https://github.com/DDMAL/Rodan/blob/develop/k8s/README.md)** — k3s pulls the `sha-<gitsha>` images from GHCR.