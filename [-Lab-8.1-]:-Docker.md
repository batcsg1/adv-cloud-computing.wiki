## Part 1 — Working with Docker

### Task 1: Confirm Docker is installed, drop sudo



---

### Task 2: Run your first container


---

### Task 3: Container view vs host view



---

### Task 4: Exit, then inspect the stopped container



---

### Task 5: Container metadata



---

### Task 6: Restart and reattach


---

## Part 2 — Building an Image

### Task 7: Create a build context



---

### Task 8–11: Dockerfile



---

### Task 12: Build the image


---

## Part 3 — Run a Container From Your Image

### Task 13: Run detached with a published port



---

### Task 14: Open the port in the security group


---

### Task 15: Verify in a browser



---

## Part 4 — Multiple Containers with Docker Compose

### Task 16: Confirm Compose is available



---

### Task 17: Project layout



---

### Task 18: Backend service


---

### Task 19: Proxy service

---

### Task 20: docker-compose.yml


---

### Task 21: Bring the example up and down



---

## Part 5 — Personalise the Tutorial

### Task 22: Reproduce, then explain


---

## Part 6 — Clean Up

### Task 23: Remove everything created



---

### Task 24: Reclaim disk space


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