## Part 1 — Working with Docker

### Task 1: Confirm Docker is installed, drop sudo

Checked if Docker was installed, had to install Docker

<img width="607" height="176" alt="image" src="https://github.com/user-attachments/assets/1e933740-2cce-4509-8e4f-8a34eb686270" />

<img width="699" height="261" alt="image" src="https://github.com/user-attachments/assets/6ec70c46-780b-481b-8dd3-335d67773dc8" />

Added the user to the `docker` group and verified my user could run Docker commands with out needing to prefix with `sudo`

<img width="263" height="49" alt="image" src="https://github.com/user-attachments/assets/0fedde74-4f8b-4f63-8464-74b3bc54222c" />


---

### Task 2: Run your first container

Running a Docker container with my username

<img width="399" height="89" alt="image" src="https://github.com/user-attachments/assets/1ac029a4-ea66-4815-89e5-edfc0105a10e" />

Installed `iproute2` inside the container

<img width="420" height="80" alt="image" src="https://github.com/user-attachments/assets/44ff7d6f-15f5-4b54-b23f-0f5f986de7d6" />

---

### Task 3: Container view vs host view

Ran the `top` command inside the container

<img width="430" height="128" alt="image" src="https://github.com/user-attachments/assets/719749e1-a6cd-46c2-a3d5-4d1a53025a56" />

Obtained the internal IP address of the container.

<img width="467" height="161" alt="image" src="https://github.com/user-attachments/assets/6f55fdb4-f156-4326-a7c4-24be366224ec" />

---

### Task 4: Exit, then inspect the stopped container

Listed the new container, now showing as an offline container.

<img width="545" height="53" alt="image" src="https://github.com/user-attachments/assets/981d662c-b2db-408e-bae0-61fe9ff3d20c" />


---

### Task 5: Container metadata

Obtained Status and IP address from the container.

The status showed as `exited`
The IP address was empty as the container wasn't running

<img width="461" height="61" alt="image" src="https://github.com/user-attachments/assets/29fb9332-9f88-4eb0-b4e0-562ac25d09d5" />


---

### Task 6: Restart and reattach

Restarted the container and verified it was recreated

<img width="482" height="76" alt="image" src="https://github.com/user-attachments/assets/2527659a-9e1b-4514-9611-3a8c4b229ed2" />

Attached to the container

<img width="217" height="20" alt="image" src="https://github.com/user-attachments/assets/2b59e51c-322d-47c3-8c7c-3efbeee9fa46" />

---

## Part 2 — Building an Image

### Task 7: Create a build context

Created the build directory

<img width="168" height="23" alt="image" src="https://github.com/user-attachments/assets/829fdd7e-ef17-4f7c-ae25-e8d29760c9cd" />


---

### Task 8–11: Dockerfile

Created a Dockerfile for running an Apache based web application

<img width="410" height="184" alt="image" src="https://github.com/user-attachments/assets/d0325e15-cbda-4abf-9ffd-a613e1aa9cc2" />


---

### Task 12: Build the image

Built the custom image from the `Dockerfile`

```bash
docker build -t batcsg1/lab8 .
```

<img width="348" height="420" alt="image" src="https://github.com/user-attachments/assets/cb160e1f-34d0-424d-9b44-4080bbb3c313" />

Had to create an HTML file for the image

<img width="416" height="292" alt="image" src="https://github.com/user-attachments/assets/713cac1a-8c29-44ed-9760-d9789d98336b" />

---

## Part 3 — Run a Container From Your Image

### Task 13: Run detached with a published port

Created a container based from the image, but the container failed to start up

<img width="642" height="103" alt="image" src="https://github.com/user-attachments/assets/525c15f4-ae93-4685-8288-9d9f9c74e683" />

Added double quotes around entrypoint path and the foreground command

<img width="422" height="176" alt="image" src="https://github.com/user-attachments/assets/f3a2132a-57c1-4591-b3df-6bd847dbe1c2" />

<img width="440" height="175" alt="image" src="https://github.com/user-attachments/assets/c3f59f95-51d4-4c15-aa98-34e1c0de7b34" />

Rebuilt the Docker image and recreated the container with the new image

<img width="731" height="75" alt="image" src="https://github.com/user-attachments/assets/cf6abd5b-9c05-48b7-99d0-1fdf8ab838f7" />



---

### Task 14: Open the port in the security group

Using existing security rule allowing all inbound traffic to port `8080`


---

### Task 15: Verify in a browser

Verified I could access the browser contents from my phone.

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/a3e74a9c-4b87-4508-b4bc-a1bfceac03e6" />

---

## Part 4 — Multiple Containers with Docker Compose

### Task 16: Confirm Compose is available

Installed the standalone binary for Docker Compose

<img width="625" height="225" alt="image" src="https://github.com/user-attachments/assets/edc26a36-5041-4179-a552-7ea4d6b9ea59" />


---

### Task 17: Project layout

Created the backend and proxy directories

<img width="384" height="77" alt="image" src="https://github.com/user-attachments/assets/e5d92b1a-9ade-4874-aaf9-1eb9120dfae3" />

---

### Task 18: Backend service

Created the backend application file in `backend/app.py`

<img width="202" height="85" alt="image" src="https://github.com/user-attachments/assets/f683886f-3e53-4e73-bf4a-f65db06a9d85" />

Created the backend `Dockerfile`

<img width="201" height="90" alt="image" src="https://github.com/user-attachments/assets/ec3786f0-f6c8-4423-a608-8a939e6d64fb" />


---

### Task 19: Proxy service

Created the `nginx.conf` for the Nginx proxy service

<img width="333" height="175" alt="image" src="https://github.com/user-attachments/assets/641818c6-1cce-48fd-9de3-774c5289720c" />


---

### Task 20: docker-compose.yml

Created the Docker Compose YAML file 

<img width="332" height="169" alt="image" src="https://github.com/user-attachments/assets/13a27732-a3a5-4792-ab00-b43fba330b9b" />

---

### Task 21: Bring the example up and down

Tried to spin up the backend and proxy instances, but got a conifguration error regarding one of the Dockerfiles

<img width="892" height="283" alt="image" src="https://github.com/user-attachments/assets/e651a200-8441-4d79-b031-3764ba968974" />

Quoted the CMD array in the `backend/Dockerfile`

<img width="174" height="77" alt="image" src="https://github.com/user-attachments/assets/b30f94d9-6e96-434f-95bb-e639bde558fb" />

<img width="893" height="173" alt="image" src="https://github.com/user-attachments/assets/d0811edf-6410-43f5-bea8-ee8f3744ee7c" />


---

## Part 5 — Personalise the Tutorial

### Task 22: Reproduce, then explain


---

## Part 6 — Clean Up

### Task 23: Remove everything created

Removed the created Docker containers and their associated images

<img width="454" height="124" alt="image" src="https://github.com/user-attachments/assets/f73ba5af-95d3-4c3c-a59d-f93acda9dca0" />


---

### Task 24: Reclaim disk space

<img width="447" height="352" alt="image" src="https://github.com/user-attachments/assets/5ebd9285-c572-4579-9ec8-22277aa9e906" />

---

### Task 25: Close the security group hole


---

## Reflection

**1. Using Figures 2 and 3 as evidence, what does a PID namespace and a network namespace each isolate a container from?**

**2. Why does publishing a port with -p on an OpenStack VM require a second, separate step before the outside world can reach it?**

**3. What is the practical difference between ENTRYPOINT and CMD, and why does it matter when someone else runs your image with extra arguments?**

**4. Concretely, what does docker compose down undo that docker compose up -d did?**

---

## Discussion

**1. In what concrete way is namespace isolation weaker than a Xen guest's isolation from dom0? What does that mean for choosing a container vs a VM?**

**2. depends_on controls start order, not readiness. Where could that gap cause a real, intermittent failure, and how would you address it?**

**3. Having built a reachable service with Xen guests, OpenStack instances, and Docker containers — what would make you choose a container over the other two?**

---

## References

-