
## Part 1 – Docker's Network Model

### Task 1: Survey what already exists



### Task 2: Launch two containers on the default bridge



---

## Part 2 – Custom Bridge Networks and Isolation

### Task 3: Create a user-defined bridge network



### Task 4: Launch two more containers on it

| Container | Network | IP address |
| --- | --- | --- |
| lab8a | bridge | |
| lab8b | bridge | |
| lab8c | lab-net | |
| lab8d | lab-net | |

### Task 5: Test the matrix predicted above

| From | To | Method | Predicted | Result |
| --- | --- | --- | --- | --- |
| lab8a | lab8b | IP | | |
| lab8a | lab8c | IP | | |
| lab8a | lab8d | name | | |
| lab8c | lab8d | IP | | |
| lab8c | lab8d | name | | |
| lab8c | lab8a | IP | | |
| lab8c | lab8a | name | | |

**Checkpoint:** pings within the same network succeed; all cross-network pings fail.

### Reflection — Part 2

**What did you observe pinging across the two networks?**



**Why did the default bridge network behave differently from lab-net, even for containers on the same network as each other?**



**What specifically would you have had to do differently at `docker network create` time for the two networks to reach each other?**



---

## Part 3 – Build a Flask Application Image

### Task 6: Set up the build context



### Task 7: Write the Dockerfile



### Task 8: Build, run, and verify

**Checkpoint:** Flask page loads in a browser; `docker logs flaskapp` shows no startup errors.



---

## Part 4 – Add an Nginx Reverse Proxy

### Task 9: Lay out the project



### Task 10: Write the proxy configuration



### Task 11: Write docker-compose.yml



### Task 12: Bring it up and verify

**Checkpoint:** app loads via nginx on port 8080; `docker network inspect app` lists both containers.



### Diagram

<!-- browser --8080--> proxy --5000--> flaskapp (app network, unpublished) -->



---

## Part 5 – Clean Up

### Task 13: Remove every container, network, and image from this lab



---

## Wrap-up and Reflection

**1. Why could lab8a never reach lab8c, regardless of whether you used an IP address or a container name?**



**2. What specifically does a user-defined bridge network provide that the default bridge network does not?**



**3. In Part 4, flaskapp's port 5000 was never published with `-p`, only exposed — yet proxy could still reach it. Explain why that works, and what would change if flaskapp and proxy were not on the same Compose network.**