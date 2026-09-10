
## Part 1 – Docker's Network Model

### Task 1: Survey what already exists

Inspected that the default Docker bridge network already exists.

<img width="440" height="533" alt="image" src="https://github.com/user-attachments/assets/ed4aac57-d38b-4386-a0f5-9a7fa8acd0b8" />

<img width="495" height="163" alt="image" src="https://github.com/user-attachments/assets/72e92a4d-f318-4575-90e6-537fe163659f" />

### Task 2: Launch two containers on the default bridge


---

## Part 2 – Custom Bridge Networks and Isolation

### Task 3: Create a user-defined bridge network

<img width="422" height="33" alt="image" src="https://github.com/user-attachments/assets/99bc5f3c-7ffb-424c-9e18-561b04be6d95" />

### Task 4: Launch two more containers on it

<img width="593" height="613" alt="image" src="https://github.com/user-attachments/assets/a35dd80c-7133-451b-9698-736763734a7f" />


### Task 5: Test the matrix predicted above

<img width="495" height="89" alt="image" src="https://github.com/user-attachments/assets/d21675d2-3d9a-4a4c-85c0-0ccd9fd7d398" />

Pinging `lab8b` from `lab8a` (same network)

<img width="455" height="203" alt="image" src="https://github.com/user-attachments/assets/eeb6cb43-9457-4e48-84f5-73bcaa4a5877" />

Pinging `lab8c` from `lab8a` (different network)

<img width="335" height="53" alt="image" src="https://github.com/user-attachments/assets/109e491d-abe9-4436-8475-a70cac514922" />


### Reflection — Part 2

**What did you observe pinging across the two networks?**

I observed I couldn't ping from `lab8a` to `lab8c` because they were on completely different networks.

**Why did the default bridge network behave differently from lab-net, even for containers on the same network as each other?**



**What specifically would you have had to do differently at `docker network create` time for the two networks to reach each other?** I would have to attach `lab8` to the `lab-net` network using the `docker network connect lab-net lab8a` command.



---

## Part 3 – Build a Flask Application Image

### Task 6: Set up the build context

<img width="204" height="44" alt="image" src="https://github.com/user-attachments/assets/f4f729cd-afc4-4579-b7d4-b8c7af4f418a" />


### Task 7: Write the Dockerfile

<img width="481" height="158" alt="image" src="https://github.com/user-attachments/assets/da46af2a-ad0b-44f7-9738-19f04883ec38" />

### Task 8: Build, run, and verify

<img width="650" height="448" alt="image" src="https://github.com/user-attachments/assets/4919df0f-298b-4941-bf50-9eb6f668a3c1" />

---

## Part 4 – Add an Nginx Reverse Proxy

### Task 9: Lay out the project

<img width="495" height="41" alt="image" src="https://github.com/user-attachments/assets/36c370a2-91a3-47fe-b736-378358b3b10b" />


### Task 10: Write the proxy configuration

<img width="315" height="154" alt="image" src="https://github.com/user-attachments/assets/2c150ebe-5f54-4d6a-b72d-e4d71b95919d" />

### Task 11: Write docker-compose.yml

<img width="394" height="263" alt="image" src="https://github.com/user-attachments/assets/b112c5ae-e298-49db-b8bc-d2caf6fabd74" />

### Task 12: Bring it up and verify

### Diagram

<!-- browser --8080--> proxy --5000--> flaskapp (app network, unpublished) -->

<img width="926" height="684" alt="image" src="https://github.com/user-attachments/assets/4b367d36-10eb-438c-ad7f-9a55d370f5ab" />

---

## Part 5 – Clean Up

### Task 13: Remove every container, network, and image from this lab

<img width="598" height="616" alt="image" src="https://github.com/user-attachments/assets/59e11101-6c25-43d0-a23f-e95de43c0d37" />

<img width="505" height="139" alt="image" src="https://github.com/user-attachments/assets/7d1ee572-d5a1-45d9-b2f4-a3cbe3f31b5d" />

---

## Wrap-up and Reflection

**1. Why could lab8a never reach lab8c, regardless of whether you used an IP address or a container name?**

Because both containers weren't on the same network, so as I result they couldn't communicate with one another.

**2. What specifically does a user-defined bridge network provide that the default bridge network does not?**

A user-defined bridge network provides automatic DNS resolution and superior container isolation that the default bridge network lacks.

**3. In Part 4, flaskapp's port 5000 was never published with `-p`, only exposed — yet proxy could still reach it. Explain why that works, and what would change if flaskapp and proxy were not on the same Compose network.**

Publishing a port (-p) creates a NAT rule mapping a host port to a container
port, opening the container to anything that can reach the host. Exposing a
port does neither — it is only metadata declaring which port the service
listens on, and adds no networking rule.

proxy could still reach flaskapp because container-to-container traffic on a
shared bridge network does not go through the host's port mappings at all.
Both containers sit on the user-defined "app" network with their own IPs, and
Docker does not filter between containers on the same bridge, so every port is
already reachable within it. Compose's embedded DNS resolved the name
"flaskapp" to its container IP, and nginx connected to 5000 directly over the
bridge. Removing the expose: line entirely would not change this.

If flaskapp and proxy were not on the same Compose network it would fail at
both steps. DNS is scoped per network, so "flaskapp" would not resolve, and
even a hardcoded IP would be dropped by Docker's inter-bridge isolation rules —
the same reason lab8a could not reach lab8c in Part 2. Working around it would
require attaching a container to both networks, or publishing port 5000 to the
host so nginx could reach it that way — which would defeat the purpose, since
5000 would then be reachable externally and the proxy could be bypassed.

