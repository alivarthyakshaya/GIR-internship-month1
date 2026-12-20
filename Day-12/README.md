#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 12 – Docker Image Management and Docker Hub Integration

## Session Overview

The session focused on managing Docker images and transferring them between a local environment and Docker Hub. It covered image naming, tagging, authentication, uploading and downloading images, and removing unwanted Docker resources.

The practical used a Java Spring Boot application image named `workshop-app:v2`, which was prepared during the previous Dockerfile session.

## Topics Covered

- Docker image management
- Docker Hub repositories
- Image names and tags
- Docker authentication
- Tagging images
- Pushing images to Docker Hub
- Pulling images from Docker Hub
- Listing and inspecting images
- Removing containers and images

## 1. Connecting to the EC2 Environment

The practical used an Ubuntu-based AWS EC2 instance to execute Docker commands.

<img width="1877" height="982" alt="Screenshot 2026-12-18 115511" src="https://github.com/user-attachments/assets/0eed3cf4-1614-4fcb-b114-a99257695e45" />

#

<img width="1338" height="642" alt="Screenshot 2026-12-19 092431" src="https://github.com/user-attachments/assets/99aa2359-dabf-4952-a098-64141f4f7f52" />


### Step 1: Open the local terminal

Move to the directory where the EC2 private key is stored.

```bash
cd ~/Downloads
```

### Step 2: Set private key permissions

```bash
chmod 400 Aws.pem
```

This command restricts access to the private key file.

### Step 3: Connect to the EC2 instance

```bash
ssh -i "Aws.pem" ubuntu@YOUR_EC2_PUBLIC_DNS
```
<img width="1115" height="752" alt="1" src="https://github.com/user-attachments/assets/f21fa666-75cf-44d5-8fc8-498ea9955f54" />

Replace `YOUR_EC2_PUBLIC_DNS` with the Public DNS address displayed in your EC2 console.

**Command explanation:**

- `ssh` establishes a secure remote connection.
- `-i` specifies the private key.
- `Aws.pem` is the EC2 key file.
- `ubuntu` is the remote login username.

On the first connection, SSH may ask for confirmation of the host. Verify that it is your intended EC2 instance before accepting.

**Security reminder:** Never upload your private key to GitHub or Docker Hub.

## 2. Inspecting Existing Docker Images

After connecting to the Ubuntu instance, check which Docker images are already available.

```bash
docker images
```

This command displays information such as:

- Repository name
- Image tag
- Image ID
- Creation time
- Image size

An alternative command is:

```bash
docker image ls
```

The practical included previously created application images such as:

```text
workshop-app:v1
workshop-app:v2
```

These images were generated during the earlier Docker deployment exercise.

<img width="1661" height="790" alt="3" src="https://github.com/user-attachments/assets/19734bbd-c574-4855-ba44-373c0fcede84" />


## 3. Docker Image Naming and Versioning

Before uploading an image, it must be associated with the appropriate Docker Hub repository.

A Docker image reference generally follows this format:

```text
USERNAME/REPOSITORY:TAG
```

Example:

```text
radhika0815/workshop-app:v2
```

The components represent:

| Component | Description |
|---|---|
| `radhika0815` | Docker Hub username or namespace |
| `workshop-app` | Repository name |
| `v2` | Image version tag |

### Why are tags important?

Tags help identify different versions of the same application image.

For example:

```text
workshop-app:v1
workshop-app:v2
workshop-app:latest
```

Using version tags makes it easier to identify and manage different releases.

## 4. Preparing the Docker Hub Repository

Docker Hub is a platform for storing and distributing Docker images.

<text color="secondary" size="xs">Website: </text> <Link url="https://hub.docker.com/" title="Docker Hub"/>

### Repository creation procedure

1. Open Docker Hub in a browser.
2. Sign in to your account.
3. Navigate to **My Hub → Repositories**.
4. Select the option to create a repository.
5. Enter `workshop-app` as the repository name.
6. Select the required visibility.
7. Create the repository.

### Repository visibility

- **Public:** Other users can access and pull the image.
- **Private:** Access is restricted to authorized users.

The practical demonstrated a repository named `workshop-app` under the trainer's Docker Hub account.

## 5. Authenticating with Docker Hub

Before uploading an image, authenticate Docker with the Docker Hub account.

Run the following command in the EC2 terminal:

```bash
docker login -u YOUR_DOCKERHUB_USERNAME
```

Replace the placeholder with your own Docker Hub username.

When prompted for a password, enter a Docker Hub Personal Access Token (PAT) if token-based authentication is being used.

### Creating a Personal Access Token

1. Sign in to Docker Hub.
2. Open **Account Settings**.
3. Navigate to **Personal access tokens**.
4. Generate a new token.
5. Provide only the permissions needed for the task.
6. Copy and securely store the token.

A successful authentication displays:

```text
Login Succeeded
```

**Important security precautions:**

- Do not enter your token directly into this README.
- Do not include it in screenshots or GitHub commits.
- Do not share it with others.
- Revoke the token if it is accidentally exposed.

## 6. Assigning a Docker Hub Tag to the Image

The existing local image must be tagged using the Docker Hub repository name before it can be pushed.

### Tagging command

```bash
docker tag workshop-app:v2 YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

Example from the trainer's practical:

```bash
docker tag workshop-app:v2 radhika0815/workshop-app:v2
```

### Verify the new image reference

```bash
docker images
```

The image list should now contain an entry similar to:

```text
YOUR_DOCKERHUB_USERNAME/workshop-app   v2
```

### What happens during tagging?

The `docker tag` command creates another reference to an existing local image.

It does not create a completely new image or upload anything to Docker Hub. The original and newly tagged references can point to the same image ID.

## 7. Uploading the Image to Docker Hub

Once the image has been tagged, upload it to the Docker Hub repository.

Execute:

```bash
docker push YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

Example:

```bash
docker push radhika0815/workshop-app:v2
```

### How does the push process work?

1. Docker identifies the image associated with the specified tag.
2. It checks which image layers need to be uploaded.
3. Missing layers are transferred to Docker Hub.
4. Existing layers may be reused.
5. Docker displays the upload result and image digest.

Some output lines may contain:

```text
Mounted from ...
```

This is normal. It means Docker Hub can reuse an existing layer instead of uploading it again.

A successful push displays a digest associated with the uploaded image.

## 8. Confirming the Uploaded Image

After the push operation, verify that the image is available in Docker Hub.

### Verification procedure

1. Open Docker Hub.
2. Navigate to **My Hub → Repositories**.
3. Select the `workshop-app` repository.
4. Open the **Tags** section.
5. Check whether the `v2` tag is listed.

The tag identifies the uploaded image version. Docker Hub also displays information such as the image digest.

This confirms that the image has been published to the selected repository.

## 9. Downloading an Image Using Docker Pull

Docker Hub can also be used to download an image to another machine or restore an image that is no longer available locally.

### Pull command

```bash
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

Example:

```bash
docker pull radhika0815/workshop-app:v2
```

After downloading, verify the image:

```bash
docker images
```

The image should appear in the local image list.

**Difference between push and pull:**

| Command | Operation |
|---|---|
| `docker push` | Uploads a local image to a registry. |
| `docker pull` | Downloads an image from a registry. |

Pulling an image only downloads it. It does not automatically create or start a container.

## 10. Removing Docker Images and Containers

The practical also covered an incorrect image-removal attempt and the correct way to clean up Docker resources.

### Understanding the incorrect command

The following command was attempted:

```bash
docker rmi $(docker images)
```

This can fail because `docker images` returns a formatted table containing headings and additional columns, rather than a clean list of image IDs.

Image removal can also fail if a container is still using the image.

### Correct cleanup procedure

**Step 1: Display all containers**

```bash
docker ps -a
```

This lists both running and stopped containers.

**Step 2: Stop a running container**

```bash
docker stop CONTAINER_NAME_OR_ID
```

Replace the placeholder with the actual container name or ID.

**Step 3: Remove the container**

```bash
docker rm CONTAINER_NAME_OR_ID
```

This removes the selected container.

**Step 4: Remove the Docker image**

```bash
docker image rm YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

An image can also be removed using its image ID:

```bash
docker image rm IMAGE_ID
```

### Important points about image removal

- Stop and remove dependent containers before removing an image.
- An image may have multiple tags pointing to the same image ID.
- All relevant references may need to be removed before the underlying image can be deleted.
- Removing a local image does not delete the image already uploaded to Docker Hub.

## 11. Command Reference

| Operation | Docker command |
|---|---|
| Display local images | `docker images` |
| List images | `docker image ls` |
| Login to Docker Hub | `docker login -u USERNAME` |
| Tag an image | `docker tag SOURCE TARGET` |
| Upload an image | `docker push USERNAME/REPOSITORY:TAG` |
| Download an image | `docker pull USERNAME/REPOSITORY:TAG` |
| List all containers | `docker ps -a` |
| Stop a container | `docker stop CONTAINER` |
| Remove a container | `docker rm CONTAINER` |
| Remove an image | `docker image rm IMAGE` |

## 12. Complete Practical Execution Sequence

The following commands summarize the image management workflow in the order used during the session.

```bash
# 1. Connect to the EC2 instance
cd ~/Downloads
chmod 400 Aws.pem
ssh -i "Aws.pem" ubuntu@YOUR_EC2_PUBLIC_DNS

# 2. Check available Docker images
docker images

# 3. Authenticate with Docker Hub
docker login -u YOUR_DOCKERHUB_USERNAME

# 4. Tag the existing application image
docker tag workshop-app:v2 YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 5. Verify the image tag
docker images

# 6. Push the image to Docker Hub
docker push YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 7. Pull the image
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 8. Check the local image list again
docker images

# 9. Check containers before cleanup
docker ps -a

# 10. Stop and remove a container if required
docker stop CONTAINER_NAME_OR_ID
docker rm CONTAINER_NAME_OR_ID

# 11. Remove the local image if required
docker image rm YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

## 13. Conclusion

This session demonstrated how Docker images can be managed and shared through Docker Hub. I understood the role of image tags, learned how to authenticate with Docker Hub, and practised uploading and downloading images using Docker commands.

The practical also explained how to inspect local images and safely remove containers and images when they are no longer needed. These operations are useful for distributing application images and making them available across different deployment environments.
