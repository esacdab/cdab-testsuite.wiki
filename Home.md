# Getting started ⚡️

* ▶️ [Test Site Preparation (this page)](#test-site-preparation)
* ⏬ [Run your first Test Scenario](Run-your-first-Local-Test-Scenario)
* ⏬ [Perform an End to End Use Case](Perform-an-E2E-Use-Case)
  

## Test Site Preparation

The Test Suite and the Test Scenarios are executed from a **Test Site** which can be any computer anywhere.

### Software requirements

For running this Test Suite properly, you only need docker installed. The getting started guide on Docker has detailed instructions for setting up Docker on [Mac](https://docs.docker.com/docker-for-mac/install), [Linux](https://docs.docker.com/install/linux/docker-ce/ubuntu) and [Windows](https://docs.docker.com/docker-for-windows/install).

Once you are done installing Docker, test your Docker installation by running the following:

```console
$ docker run hello-world

Hello from Docker.
This message shows that your installation appears to be working correctly.
...
```

### Using the Test Suite container

It is higly recommended to use the Test Suite from a container to ensure benchmark isolation as we do in this benchmark.
The Test Suite is packaged and delivered as a [Docker](https://docker.com) image ready to run Test Scenarios.

You can either

👷‍♀️ [Build and deploy your own Test Suite ](Building-The-Test-Suite)

or

🚢 Use the [latest release version](https://hub.docker.com/repository/docker/esacdab/testsuite) available on Docker Hub as [ghcr.io/esacdab/cdab-testsuite::latest](https://github.com/esacdab/cdab-testsuite/pkgs/container/cdab-testsuite)

Pull the latest version of the image with this command

```console
$ docker pull ghcr.io/esacdab/cdab-testsuite:latest

latest: Pulling from ghcr.io/esacdab/cdab-testsuite:latest
af4b0a2388c6: Already exists
c62fd00f9e96: Pulling fs layer
6689ef7e656b: Pulling fs layer
...
Status: Downloaded newer image for ghcr.io/esacdab/cdab-testsuite:latest
ghcr.io/esacdab/cdab-testsuite:latest
```

In this guide, we assume using a locally packaged Test Suite so we will refer to `ghcr.io/esacdab/cdab-testsuite:latest` as the docker image. Please substitute with your image tag.

### Prepare the Test Suite configuration (config.yaml)

In this Getting Started Guide, we will copy the [sample configuration file](../blob/main/src/cdab-client/config.sample.yaml) that is ready to be used.
The only necessary step is to set the credentials with yours.

> [!TIP]  
> A detailed description of all the configuration elements are available in the [Configure the Test Suite](Configure-The-Test-Suite) page.

First download the [config.sample.yaml](../blob/main/src/cdab-client/config.sample.yaml) to your working directory as `config.yaml`

For instance, we will set the credentials for the CDSE.

CDSE uses the username and the password that you set at the registration of the [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/).

Edit the downloaded `config.yaml` and find the `cdse` section in `service_providers` node. Change the `username:password` string by your username and password.

```yaml
...
  cdse:
    max_catalogue_thread: 1
    max_download_thread: 2
    data:
      url: https://catalogue.dataspace.copernicus.eu/odata/v1
      credentials: username:password
...
```

If you have an account that allows you to use cloud resources, you can set the cloud access and account settings for the [remote tests scenarios](./Test-Scenarios-Description.md#remote-test-scenarios).
This configuration is dsescribed in the [Test Suite configuration compute section](./Configure-The-Test-Suite.md#service_providersnamecompute-node).

🎉  Your are now ready for the next step:

> ⏭️ [Run your first Test Scenario](Run-your-first-Local-Test-Scenario)
