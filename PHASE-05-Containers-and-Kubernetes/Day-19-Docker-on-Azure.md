# Docker on Azure

```sh
              YOUR COMPUTER
                   |
                   |
             Docker Build
                   |
                   v
             Docker Image
             myapp:v1
                   |
                   | docker tag
                   v
        +----------------------+
        | Azure Container      |
        | Registry             |
        |                      |
        | myacr.azurecr.io     |
        |                      |
        |  └── myapp           |
        |       ├── v1         |
        |       └── latest     |
        +----------+-----------+
                   |
             docker pull
                   |
                   v
              Docker Host
                   |
                   v
               Container
```



