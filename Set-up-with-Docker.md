> ⚠️ **Outdated — historical reference only.** This page describes a pre-Docker / pre-k3s setup that no longer matches Rodan. To run Rodan locally see **[Working on Rodan](Working-on-Rodan)**; for production see **[k8s/README.md](https://github.com/DDMAL/Rodan/blob/develop/k8s/README.md)**.

Copy kakadu source code v7_7-01239N.zip to the same folder as Dockerfile.

`docker build -t rodan .`

`docker run -p 0.0.0.0:80:80 -p 0.0.0.0:5432:5432 -p 0.0.0.0:5672:5672 -t -i rodan:latest`
