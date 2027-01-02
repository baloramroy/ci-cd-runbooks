# SOP 05: Docker Build Agent Maintenance and Cleanup

## 1. Objective

To establish a routine maintenance procedure for the Jenkins Docker Build Agent to ensure efficient resource utilisation, sufficient disk space, and reliable Docker build operations.

This SOP covers Docker storage monitoring, unused resource cleanup, Jenkins workspace maintenance, and basic system health checks.

## 2. Scope

This SOP covers:

1. Monitoring Docker disk usage.
2. Monitoring host disk and memory utilisation.
3. Inspecting Docker images, containers, and volumes.
4. Cleaning unused Docker resources.
5. Managing Docker build cache.
6. Maintaining Jenkins workspace directories.
7. Reviewing Docker service health.
8. Performing routine maintenance verification.

**Out of Scope:**

- Docker Engine upgrades.
- Docker storage migration.
- Jenkins Controller backup and restoration.
- Automated maintenance scheduling.
- Production container orchestration.

These activities should be documented separately.

## 3. Infrastructure Details

| Component | Configuration |
|---|---|
| Host Role | Jenkins Docker Build Agent |
| Operating System | RHEL 9 / CentOS Stream 9 |
| Agent User | `jenkins-agent` |
| Agent Home | `/home/jenkins-agent` |
| Jenkins Workspace | `/home/jenkins-agent/workspace` |
| Docker Service | `docker.service` |
| Docker Storage | `/var/lib/docker` |
| Docker Build Cache | Managed by Docker |
| Agent Label | `linux-build` |

## 4. Prerequisites

Before performing maintenance:

- Docker Engine is installed and running.
- Jenkins Build Agent is connected.
- Administrative access is available.
- The maintenance operator understands which containers and images belong to active jobs.
- No critical Docker build or deployment operation is in progress.
- Required images and data are backed up or available from their original sources.

**Important:** Do not perform cleanup while Jenkins jobs are actively building or using Docker resources.

## 5. Procedure

### 5.1. Monitor Host Disk Usage

Check the available filesystem space:

```bash
df -h
```

Check the Docker storage filesystem:

```bash
df -h /var/lib/docker
```

Check the Jenkins workspace filesystem:

```bash
df -h /home/jenkins-agent/workspace
```

Review filesystem utilisation and identify partitions approaching capacity.

For this lab, investigate further when filesystem utilisation reaches 80%. Treat 90% or above as a high-priority condition requiring action.

### 5.2. Monitor Docker Storage Usage

Docker provides a built-in command to display resource utilisation.

Run:

```bash
docker system df
```

Example output:

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          10        4         3.2GB     1.5GB
Containers      5         2         500MB     300MB
Local Volumes   3         1         1.0GB     500MB
Build Cache     12        0         2.0GB     2.0GB
```

The values above are examples.

Check detailed storage usage:

```bash
docker system df -v
```

This provides additional information about images, containers, and volumes.

### 5.3. Inspect Running and Stopped Containers

List running containers:

```bash
docker ps
```

List all containers, including stopped containers:

```bash
docker ps -a
```

Review container names, image names, status, and creation dates.

Inspect a specific container:

```bash
docker inspect <CONTAINER_NAME>
```

Check container logs when necessary:

```bash
docker logs <CONTAINER_NAME>
```

**Purpose:** Identify old or stopped containers that are no longer required before removing them.

### 5.4. Inspect Docker Images

List available images:

```bash
docker images
```

List images with their IDs:

```bash
docker image ls --no-trunc
```

Inspect a specific image:

```bash
docker image inspect <IMAGE_NAME>:<TAG>
```

Identify:

- Old application image versions.
- Untagged images.
- Unused test images.
- Images that are still required by active containers or future jobs.

Do not remove an image simply because it is old. Confirm that it is no longer required.

### 5.5. Inspect Docker Volumes

List Docker volumes:

```bash
docker volume ls
```

Inspect a specific volume:

```bash
docker volume inspect <VOLUME_NAME>
```

Volumes may contain persistent application data.

**Important:** Never remove a volume without confirming that its data is no longer required. Volume deletion can permanently remove stored data.

### 5.6. Clean Stopped Containers

Docker may retain stopped containers after testing or failed jobs.

List stopped containers:

```bash
docker ps -a --filter "status=exited"
```

Remove a specific stopped container:

```bash
docker rm <CONTAINER_NAME>
```

To remove all stopped containers after reviewing them:

```bash
docker container prune
```

Docker will request confirmation before removal.

This command removes stopped containers, not running containers.

### 5.7. Clean Unused Docker Images

Review dangling images:

```bash
docker images -f "dangling=true"
```

Remove dangling images:

```bash
docker image prune
```

To review unused images that are not referenced by any container:

```bash
docker image ls -a
```

If broader image cleanup is required:

```bash
docker image prune -a
```

**Warning:** The `-a` option removes all images not currently referenced by a container. Jenkins may need to download these images again during future builds.

Use this command only after reviewing the impact.

### 5.8. Clean Docker Build Cache

Docker BuildKit maintains build cache to speed up subsequent image builds.

Check build cache usage:

```bash
docker builder du
```

Remove unused build cache:

```bash
docker builder prune
```

To remove more extensive unused build cache:

```bash
docker builder prune -a
```

**Warning:** Removing build cache can increase the time required for future Docker builds because Docker may need to rebuild layers.

Use the standard prune command for routine maintenance.

### 5.9. Clean Unused Docker Networks

List available networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect <NETWORK_NAME>
```

Remove unused networks:

```bash
docker network prune
```

Only networks that are not used by containers are eligible for removal.

### 5.10. Clean Unused Docker Volumes

Review volumes before cleanup:

```bash
docker volume ls
```

Inspect the volumes and verify that their data is no longer required.

Remove a specific unused volume:

```bash
docker volume rm <VOLUME_NAME>
```

Remove unused volumes after confirming that they are safe to delete:

```bash
docker volume prune
```

**Warning:** Volume cleanup can permanently delete data. Never perform this operation without checking volume ownership and usage.

### 5.11. Perform General Docker Cleanup

After reviewing containers, images, networks, and cache, Docker provides a general cleanup command:

```bash
docker system prune
```

This removes eligible unused Docker resources, including:

- Stopped containers.
- Unused networks.
- Dangling images.
- Build cache not currently in use.

For routine maintenance, this is safer than automatically using aggressive cleanup options.

**Avoid running the following without a specific requirement:**

```bash
docker system prune -a --volumes
```

This can remove unused images, build cache, and unused volumes. It may result in image downloads, longer builds, or permanent data loss.

### 5.12. Maintain Jenkins Workspace

Jenkins creates workspace directories for Pipeline jobs.

List workspace directories:

```bash
ls -lah /home/jenkins-agent/workspace
```

Check workspace disk usage:

```bash
du -sh /home/jenkins-agent/workspace
```

Identify the largest workspace directories:

```bash
du -sh /home/jenkins-agent/workspace/* 2>/dev/null | sort -h
```

Check workspace ownership:

```bash
ls -ld /home/jenkins-agent/workspace
```

Check the Jenkins Agent user's write access:

```bash
sudo -u jenkins-agent test -w /home/jenkins-agent/workspace \
  && echo "Workspace is writable" \
  || echo "Workspace is not writable"
```

**Workspace cleanup considerations:**

- Do not manually delete workspace directories while Jenkins jobs are running.
- Do not remove active job workspaces.
- Use Jenkins job configuration or Pipeline cleanup steps for regular workspace cleanup.
- Keep any required build artifacts outside the workspace before removing it.

### 5.13. Review Docker Service Health

Check Docker service status:

```bash
systemctl status docker
```

Check whether the service is active:

```bash
systemctl is-active docker
```

Review recent Docker service logs:

```bash
journalctl -u docker -n 100 --no-pager
```

Check Docker daemon information:

```bash
docker info
```

If Docker is unexpectedly stopped, investigate the service logs before restarting it.

If a restart is necessary and no critical jobs are running:

```bash
systemctl restart docker
```

Verify the service again:

```bash
systemctl is-active docker
```

**Warning:** Restarting Docker may interrupt running containers and active builds. Coordinate the restart with Jenkins job activity.

### 5.14. Monitor System Resources

Check memory usage:

```bash
free -h
```

Check CPU and memory utilisation:

```bash
top
```

Check disk usage:

```bash
df -h
```

Check inode utilisation:

```bash
df -i
```

Check the largest directories under Docker storage:

```bash
du -xhd1 /var/lib/docker 2>/dev/null | sort -h
```

These checks help identify whether Docker build failures are caused by disk, memory, or system resource constraints.

## 6. Recommended Maintenance Schedule

| Activity | Recommended Frequency |
|---|---|
| Check Docker service status | Daily |
| Check host disk utilisation | Daily |
| Check Docker storage usage | Weekly |
| Review stopped containers | Weekly |
| Review unused images | Weekly |
| Review Docker build cache | Weekly |
| Review workspace usage | Weekly |
| Remove unused Docker resources | As required |
| Review Docker service logs | Weekly |
| Review overall system resources | Monthly |

These are suggested intervals for the lab. Adjust them according to build frequency and available storage.

## 7. Troubleshooting

| Problem | Possible Cause | Resolution |
|---|---|---|
| Docker disk usage is high | Images, containers, or build cache consume storage | Review `docker system df -v` |
| Docker build fails with no space left | Filesystem capacity exhausted | Review Docker and workspace storage |
| Docker service fails to start | Daemon configuration or storage issue | Review `journalctl -u docker` |
| Jenkins workspace is full | Old workspace files or build artifacts | Review and clean unused workspace data |
| Docker image is missing after cleanup | Image was removed during maintenance | Pull or rebuild the required image |
| Build becomes slower after cleanup | Build cache was removed | Allow Docker to rebuild the cache |
| Container is unexpectedly unavailable | Container was stopped or removed | Review container status and Jenkins job activity |

## 8. Maintenance Safety Guidelines

1. Always check active Jenkins jobs before performing cleanup.
2. Review Docker resources before removing them.
3. Never delete `/var/lib/docker` manually.
4. Never remove Docker volumes without checking their data.
5. Avoid aggressive cleanup commands unless necessary.
6. Do not restart Docker during active builds.
7. Keep sufficient disk space for Docker image layers and build cache.
8. Verify Docker service health after maintenance.
9. Record significant cleanup activities.
10. Ensure important images can be retrieved from the registry or rebuilt from source.

## 9. Final Verification

After maintenance, run the following commands:

```bash
systemctl is-active docker

docker info

docker system df

docker ps

docker images

df -h

df -i

free -h
```

Verify that:

- Docker service is active.
- Docker daemon is responding.
- Required containers are still available.
- Required images are available or can be retrieved.
- Sufficient disk space is available.
- The Jenkins workspace is accessible.
- System resources are within acceptable limits.

## 10. Completion Checklist

- [ ] Docker service status checked.
- [ ] Host disk usage checked.
- [ ] Docker storage usage reviewed.
- [ ] Running and stopped containers reviewed.
- [ ] Docker images reviewed.
- [ ] Docker volumes reviewed.
- [ ] Unused containers cleaned if required.
- [ ] Unused images cleaned if required.
- [ ] Build cache reviewed and cleaned if required.
- [ ] Unused networks reviewed.
- [ ] Jenkins workspace usage reviewed.
- [ ] Docker service logs reviewed.
- [ ] System resource utilisation checked.
- [ ] Final verification completed.

## 11. Expected Outcome

After completing this SOP, the Jenkins Docker Build Agent should maintain sufficient storage and system resources for reliable Docker image builds.

Routine maintenance should reduce unnecessary resource consumption while protecting active containers, required images, persistent data, and Jenkins build operations.

**End of SOP 05 – Docker Build Agent Maintenance and Cleanup**