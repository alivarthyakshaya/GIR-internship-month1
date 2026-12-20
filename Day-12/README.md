

#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 12 – Managing and Sharing Docker Images

## 1. Overview

Docker image management is the process of creating, identifying, storing, transferring, and deleting Docker images. These operations help developers maintain different application versions and make images available across multiple environments.

Docker Hub acts as an online registry where Docker images can be uploaded, stored, and shared. Images stored in a repository can also be downloaded to another machine whenever required.

## 2. Understanding Docker Hub

Docker Hub is a public cloud-based registry for Docker images. It allows users to maintain repositories and distribute container images.

Repositories can be configured as:
- **Public:** Images can be accessed by other users.
- **Private:** Access is restricted to authorized users.

## 3. Image Naming and Tagging

A Docker image reference generally contains a username, repository name, and tag.

```text
username/repository:tag
```

Tags help identify specific versions of an application. For example:

```bash
docker tag workshop:v2 username/workshop:v2
```

This creates another reference to the existing local image with the Docker Hub repository name. Replace `username` with your Docker Hub username.

## 4. Docker Hub Authentication

Before uploading an image, Docker Hub authentication is required. Users can create an access token from their Docker Hub account and use it to authenticate through the terminal.

```bash
docker login -u <username>
```

When prompted, provide the access token instead of exposing your account password.

**Security note:** Never include your access token or password in a README, source code, or public repository.

## 5. Uploading and Downloading Images

Docker provides two important commands for transferring images:

**Push – Upload an image**

```bash
docker push username/repository:tag
```

**Pull – Download an image**

```bash
docker pull username/repository:tag
```

The push operation transfers an image to Docker Hub, while pull retrieves the image from the remote repository to the local Docker environment.

## 6. Docker Image Management Commands

| Command | Function |
|---|---|
| `docker images` | Displays images stored locally. |
| `docker ps` | Lists currently running containers. |
| `docker ps -a` | Shows all containers, including stopped ones. |
| `docker tag` | Assigns a repository name and tag to an image. |
| `docker login` | Authenticates with Docker Hub. |
| `docker push` | Uploads an image to a registry. |
| `docker pull` | Downloads an image from a registry. |
| `docker rmi` | Deletes a local image. |

## 7. Practical Implementation

### Step 1: Preparing the EC2 Connection

Opened the AWS EC2 connection details and obtained the PEM key required to connect securely to the Ubuntu instance.

<img width="1877" height="982" alt="Screenshot 2026-12-18 115511" src="https://github.com/user-attachments/assets/7a44484d-a4a8-4569-95f5-8c65ea1bf06f" />

#

<img width="1338" height="642" alt="Screenshot 2026-12-19 092431" src="https://github.com/user-attachments/assets/83dc73ef-8148-417c-9c8e-b5919c5dd873" />


### Step 2: Generating a Docker Hub Access Token

Visited Docker Hub and accessed the account security settings. Created a new access token to authenticate Docker commands from the EC2 terminal.

The generated token was used for the login process instead of directly sharing account credentials.

<img width="1882" height="517" alt="2" src="https://github.com/user-attachments/assets/e5c35b71-99fe-4700-8ebc-d1e630f23862" />


### Step 3: Connecting to EC2 and Inspecting Docker Resources

Opened Git Bash and connected to the EC2 instance using the PEM key. Once connected, checked the existing Docker images and containers.

```bash
docker images
docker ps
docker ps -a
```

These commands provided information about the locally stored images, running containers, and previously created containers.

<img width="1115" height="752" alt="1" src="https://github.com/user-attachments/assets/45c530cb-ac44-4147-9deb-763790e57681" />


### Step 4: Authenticating with Docker Hub

Executed the Docker login command in the terminal using the Docker Hub username.

```bash
docker login -u <username>
```

Completed authentication using the access token. After logging in successfully, checked the available images again before proceeding with the upload.

<img width="1115" height="752" alt="1" src="https://github.com/user-attachments/assets/1371cd87-e8e7-465f-8a77-604c8cd11f36" />


### Step 5: Assigning a Docker Hub Repository Tag

Prepared the existing workshop image for uploading by assigning it a Docker Hub repository reference.

```bash
docker tag <local-image>:<local-tag> <username>/<repository>:<tag>
```

The new tag associates the local image with the destination repository. It does not rebuild the image or create a separate copy of its layers.

<img width="1158" height="771" alt="4" src="https://github.com/user-attachments/assets/b50bb2df-093d-4a89-81a4-bcee793ddc74" />


### Step 6: Uploading the Image

Used the Docker push command to transfer the tagged image to Docker Hub.

```bash
docker push <username>/<repository>:<tag>
```

Docker uploaded the required image layers to the specified repository.

<img width="1225" height="781" alt="9" src="https://github.com/user-attachments/assets/74d9de9b-98b3-4c5e-af6b-6dffc951d90e" />


### Step 7: Confirming the Uploaded Repository

Opened Docker Hub and navigated to the repositories section of the account. Checked the workshop repository and verified that the uploaded image tag was available.

<img width="1158" height="771" alt="4" src="https://github.com/user-attachments/assets/800a39d1-8d05-40b9-9c3c-0990188282d7" />

#

<img width="1908" height="921" alt="5" src="https://github.com/user-attachments/assets/e68d85cd-25f7-4338-9bf4-b640d8d124f6" />

#

<img width="1907" height="842" alt="6" src="https://github.com/user-attachments/assets/8c7aab4b-8abb-43d1-add7-e2240e2f5a93" />

#

<img width="1867" height="870" alt="7" src="https://github.com/user-attachments/assets/43263b36-f039-4c8b-8451-f48c4158c6bd" />

#

<img width="1905" height="732" alt="8" src="https://github.com/user-attachments/assets/71b59bf5-9ab6-4703-aebf-c516b4299414" />

### Step 8: Deleting the Local Image

Returned to the EC2 terminal and removed the selected local image using its image ID.

```bash
docker rmi <image_id>
```

This operation removed the image from the local Docker environment, provided that no existing container was using it.

<img width="992" height="986" alt="10" src="https://github.com/user-attachments/assets/a6485dec-46c4-409c-a167-356f4303cb25" />


### Step 9: Checking the Remote Repository Again

Visited Docker Hub once more and inspected the repository after removing the local image.

The uploaded image remained available in Docker Hub. This demonstrates that deleting an image from the EC2 instance does not remove its remote repository version.

<img width="1882" height="991" alt="11" src="https://github.com/user-attachments/assets/5f72da81-9262-4b94-919e-ceb3461b2bdd" />

#

<img width="1880" height="682" alt="12" src="https://github.com/user-attachments/assets/93814ca9-56b1-43da-8a87-a67280a6403d" />


### Step 10: Downloading the Image Again

Retrieved the image from Docker Hub using the pull command.

```bash
docker pull <username>/<repository>:<tag>
```

Docker downloaded the image layers and restored the image to the local environment.

<img width="1347" height="570" alt="image" src="https://github.com/user-attachments/assets/5e8c242e-8459-413d-afb1-cdd876320ac7" />

### Step 11: Verifying the Download

After the pull operation finished, listed the locally available images.

```bash
docker images
```

Verified that the workshop image was present again with the expected repository name and tag.

<img width="1467" height="581" alt="14" src="https://github.com/user-attachments/assets/f0ffef19-3435-481a-a6bd-a0110b6cbd92" />


### Step 12: Cleaning Up Local Images

Finally, inspected and removed the local Docker images as part of the cleanup exercise.

```bash
docker rmi $(docker images -q)
docker images
```

The first command attempts to remove all locally listed images. Docker may refuse to remove images that are being used by containers or are otherwise protected. Stop and remove dependent containers first, and avoid using this command on systems where other images are needed.

<img width="1476" height="1050" alt="15" src="https://github.com/user-attachments/assets/43c97d21-1b45-452e-aeb2-86640e110d1d" />


## 8. Important Observations

- Docker Hub provides a centralized location for storing and sharing images.
- Image tags help distinguish between application versions.
- Authentication is required for operations involving private repositories and for uploading images.
- Pushing an image stores it remotely, while pulling retrieves it locally.
- Removing a local image does not remove the corresponding image from Docker Hub.
- Images can be downloaded again whenever they are needed.

## 9. Conclusion

This practical session focused on managing Docker images and transferring them between an EC2 environment and Docker Hub. The activities included creating an access token, authenticating with Docker Hub, assigning repository tags, uploading images, verifying remote storage, deleting local images, and downloading them again.

The exercise demonstrated the role of container registries in maintaining and distributing application images. It also provided an understanding of how local Docker resources and remotely stored images are managed independently.

