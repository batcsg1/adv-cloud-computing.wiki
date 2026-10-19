## Part 1 – Rebuild the Lab 10.2 Stack

### Task 1: Confirm your node and cluster are up

Authenticated into AWS

<img width="479" height="95" alt="image" src="https://github.com/user-attachments/assets/022bc8aa-6ae0-4014-b40f-95f8c3b8b3fa" />

Initialized the Terraform backend and created the infrastructure

<img width="421" height="300" alt="image" src="https://github.com/user-attachments/assets/00496469-1efa-4a9d-ae25-d6796bf3a33d" />

Remoted into the K8s machine

<img width="440" height="477" alt="image" src="https://github.com/user-attachments/assets/b68a1ab8-df3a-44a0-ad81-337b8d710692" />

Installed Docker and MicroK8s

<img width="597" height="388" alt="image" src="https://github.com/user-attachments/assets/27633a2e-b782-4c86-b47c-822cfeb4c4a6" />

Verified microk8s was running

<img width="518" height="407" alt="image" src="https://github.com/user-attachments/assets/87d2e02a-4427-484c-b085-85663c6626e9" />


### Task 2: Enable the addons this lab needs

Enabled microk8's local DNS, registry, helm and metrics server

<img width="473" height="384" alt="image" src="https://github.com/user-attachments/assets/341f775a-0dc2-4955-a41f-34ca27886e54" />

Added `kubectl` and `helm` as Snap aliases

<img width="402" height="85" alt="image" src="https://github.com/user-attachments/assets/72e3cc88-7f75-49fc-8c7a-94c73ad26f45" />


### Task 3: Fetch the project and build the images

SCPed the project zip file to the management machine

<img width="726" height="106" alt="image" src="https://github.com/user-attachments/assets/f435a841-eb9f-4af1-9ea5-a86bdc6ea7cd" />

Scped the project zip from the management machine to the microk8s node

<img width="716" height="41" alt="image" src="https://github.com/user-attachments/assets/9f9924a0-7306-4334-9f88-8645470d676b" />

Extracted project code on the microk8s machine

<img width="583" height="368" alt="image" src="https://github.com/user-attachments/assets/3812ed95-b4eb-48c1-b9c5-c1e4a032dab0" />

Built the project images

<img width="597" height="312" alt="image" src="https://github.com/user-attachments/assets/b589aba8-d341-4b1b-8cb3-0ab2a8e7ed42" />

Notes:

### Task 4: Deploy the application

Applied the manifests and deployed the application

<img width="473" height="186" alt="image" src="https://github.com/user-attachments/assets/f69f15de-219a-4376-a60d-c7ffc2e6caa8" />


---

## Part 3 – Instrument the Application


### Task 7: Scrape your own application by hand

<img width="597" height="297" alt="image" src="https://github.com/user-attachments/assets/0aa3e9fd-56a6-49c9-ba4f-9f5010546078" />

### Task 8: Generate some traffic and watch the numbers move

Generated some traffic and got the metrics

<img width="598" height="365" alt="image" src="https://github.com/user-attachments/assets/7629615c-ef95-40af-8034-1d878c2b793c" />

<img width="449" height="163" alt="image" src="https://github.com/user-attachments/assets/f32f9b7f-8fc1-4681-aec2-fdfaa134bf7e" />

### Task 9: Confirm the health endpoint is excluded

<img width="598" height="204" alt="image" src="https://github.com/user-attachments/assets/91e5c219-17e5-455d-9812-75208222209a" />

### Task 10: Stop the port-forward

<img width="265" height="33" alt="image" src="https://github.com/user-attachments/assets/fc36bf57-1f58-454a-9521-16ad257bdbef" />

---

## Part 4 – Install Prometheus and Grafana

### Task 11: Add the chart repository

Used Helm to install the Helm charts for Prometheus
Search for the Prometheus stack repos

<img width="596" height="245" alt="image" src="https://github.com/user-attachments/assets/b83cc68a-1ebe-497f-8605-a0d479d317f1" />

### Task 12: Review the values file before installing

<img width="458" height="413" alt="image" src="https://github.com/user-attachments/assets/4176b604-804a-492d-85dc-9f450b2f33ec" />

### Task 13: Install the stack

- Created a monitoring namespace for K8s
- Installed the Kube Prometheus Stack from the Helm repositories

<img width="602" height="523" alt="image" src="https://github.com/user-attachments/assets/e085f3b5-3f9e-44eb-9877-044744f8c55b" />


Notes:

### Task 14: Record what you installed

<img width="602" height="240" alt="image" src="https://github.com/user-attachments/assets/a14570a2-1aa6-42dc-9cc5-65394436245e" />

Chart version: 


### Task 15: Open the three user interfaces

Viewed the public Prometheus endpoint

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/c48dc3f8-ff65-49b4-b732-dde077496ff7" />

Viewed the public Grafana endpoint

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/50cc2411-f608-4e64-a7ac-b09a887a577f" />

Viewed the Prometheus Alert Manager endpoint

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/d250c616-0ac9-47d7-9d8f-3aea372ab956" />


### Task 16: Look at the Targets page

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/3d349a2b-b6ff-420a-9749-270c3e02498b" />

---

## Part 5 – Monitoring Software You Cannot Modify

### Task 17: Look at the sidecar you already deployed

<img width="451" height="293" alt="image" src="https://github.com/user-attachments/assets/0fc08f8a-d0c3-4123-86b3-757f323314e6" />

### Task 18: Verify the exporter is translating

<img width="603" height="82" alt="image" src="https://github.com/user-attachments/assets/4efdee04-81fe-4abc-b568-0e955ad6a0eb" />

---

## Part 6 – Tell Prometheus What to Scrape

### Task 19: Read and apply the ServiceMonitors

<img width="466" height="198" alt="image" src="https://github.com/user-attachments/assets/bcb63cd2-6ab4-431e-950e-c486e8e29810" />

Applied the monitoring manifests

<img width="480" height="101" alt="image" src="https://github.com/user-attachments/assets/501bd001-261c-48fe-b20f-bfe277647f23" />

### Task 20: Confirm the targets appeared

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/56b4ba43-fd8a-4069-8484-686ebdab5b13" />

---

## Part 7 – Query Your Data with PromQL

### Task 21: Raw counters vs rate()

Raw values:

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/c610c459-21b3-4651-8c23-97859c0c71f5" />

Graph:

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/69fb4838-86c4-44cc-8b99-6b5a76da0a6c" />

### Task 22: Aggregate across replicas

`sum(rate(flask_http_request_total[5m]))`

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/3917b313-a2ea-4f01-ab32-0f6d0afc5cff" />


### Task 23: Compute an error ratio

```promql
sum(rate(flask_http_request_total{status=~"5.."}[5m]))
/
sum(rate(flask_http_request_total[5m]))
```

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/01f9ce59-2c77-43c0-8863-561fddd1e593" />

Generated requests towards the Demo application

<img width="596" height="194" alt="image" src="https://github.com/user-attachments/assets/54681b59-1102-4ffd-8fb6-0ca1307928aa" />

### Task 24: Compute latency percentiles

```promql
histogram_quantile(
0.95,
sum by (le) (rate(flask_http_request_duration_seconds_bucket[5m]))
)
```

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/c0318ed0-a697-498f-af3a-727eee371495" />


### Task 25: Query your own business metrics

```promql
<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/4dbea679-e6ad-427e-8fe3-25a00b09dec8" />

```

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/4f3180b2-6c55-4010-b8a4-34aa322f4a6a" />


### Task 26: CPU and memory per container

#### CPU:
```promql
sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="demo",
container!=""}[5m]))
```

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/8240ca7c-34a3-4442-b5c3-d13d3a4a7439" />

#### Memory:
```promql
sum by (pod) (container_memory_working_set_bytes{namespace="demo",
container!=""})
```

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/45a5425e-ecd0-4e64-81de-1c6ff360acf0" />

Notes:

### Task 27: Cluster object state from kube-state-metrics

```promql
kube_deployment_status_replicas_ready{namespace="demo"}
```

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/d12c25c0-24c1-4c98-b4f5-3dc0d9475878" />

```promql
kube_deployment_spec_replicas{namespace="demo"}
```

<img width="360" height="800" alt="image" src="https://github.com/user-attachments/assets/b5a3bfcc-07ee-4f88-b5aa-9be10e3d4190" />

```promql
increase(kube_pod_container_status_restarts_total{namespace="demo"}[1h])
```

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/13a4a991-992c-40a2-bab0-f4e4b13b3969" />

---

## Part 8 – Build a Grafana Dashboard

### Task 28: Confirm the data source

Confirmed Prometheus is setup as a data source

### Task 29: Explore the dashboards you already have

<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/35d32351-24b6-4ca7-972a-1d3adba889cc" />

### Task 30: Build a panel by hand

Created a tunnel to the Grafana instance

```bash
ssh -v -i -t .\batcsg1-new-keypair.pem -L 30030:localhost:30030 -t ubuntu@54.159.53.187 "ssh -i ~/terraform-k8s-app/k8s-app-key -N -L 30030:localhost:30030 ubuntu@3.81.202.41"
```
<img width="1010" height="622" alt="image" src="https://github.com/user-attachments/assets/6255eec4-a9b6-4945-a53a-4fa4fad04113" />

### Task 31: Add a latency panel with three series

<img width="372" height="205" alt="image" src="https://github.com/user-attachments/assets/27854818-b073-4c58-898e-834da6134e51" />


### Task 32: Import the complete dashboard

<img width="1012" height="634" alt="image" src="https://github.com/user-attachments/assets/f34aaf92-22a2-430b-aafc-fe2dea275a8d" />


### Task 33: Watch a failure appear on the dashboard

<img width="723" height="40" alt="image" src="https://github.com/user-attachments/assets/04780566-c456-4115-b69b-3ecbb32f6038" />

<img width="542" height="283" alt="image" src="https://github.com/user-attachments/assets/25414baf-42a6-47c5-a0d4-6861a3d26f72" />

---

## Part 9 – Alerting

### Task 34: Read the alert rules

<img width="766" height="378" alt="image" src="https://github.com/user-attachments/assets/9ea0291b-7588-4a12-b9a0-d9423cb5d926" />

### Task 35: Apply the rules

<img width="800" height="135" alt="image" src="https://github.com/user-attachments/assets/17a545c0-9436-4b39-b63f-9ae6a680a9fa" />

### Task 36: Make one fire

<img width="1033" height="159" alt="image" src="https://github.com/user-attachments/assets/e77caa37-8390-4a03-9a9f-bd5e76729673" />


### Task 37: Make a different kind of alert fire

Before:

<img width="1021" height="253" alt="image" src="https://github.com/user-attachments/assets/f49febe9-4ff4-4a47-a842-ca8a2fd0cd48" />

Rescaled the Redis instance to 1 replica

<img width="914" height="41" alt="image" src="https://github.com/user-attachments/assets/cf2515e8-ebd0-426f-8516-a1751c39b1b1" />

After:

<img width="552" height="480" alt="image" src="https://github.com/user-attachments/assets/666d3575-651e-4bbd-b874-ff1b34a69d85" />


### Task 38: Run the self-check

Got 17 passes and 8 failures

<img width="675" height="635" alt="image" src="https://github.com/user-attachments/assets/5ba84a6f-57fc-46ef-bcc0-2e39cea3f82e" />

Found the issue was in the script where `wget` was being used in the Prometheus pod, but had to use `curl` since `wget` wasn't installed.

<img width="1014" height="451" alt="image" src="https://github.com/user-attachments/assets/fe7bfa04-f229-40b6-8bb8-ee2c972eb02c" />

Verified the script returned 25 passes

<img width="635" height="635" alt="image" src="https://github.com/user-attachments/assets/48616f8e-96df-4e8b-9d85-89889cb434a0" />

