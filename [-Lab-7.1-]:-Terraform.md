## Part 1 – Install Terraform and Prepare Your Credentials

### Task 1: Install Terraform

Installed the pre-requistes

<img width="645" height="446" alt="image" src="https://github.com/user-attachments/assets/00c54986-5396-4a43-95e2-5553ab4213ac" />

Curled the signing key for the Hashicorp repo and added the repo manually

<img width="401" height="102" alt="image" src="https://github.com/user-attachments/assets/7978fc78-f8f7-487f-9963-2b4a6aba2fa2" />

Failed to install Terraform as the current version isn't supported by my instance's version of Ubuntu..

<img width="573" height="192" alt="image" src="https://github.com/user-attachments/assets/fb28dd6c-c322-4454-9a56-025409935312" />

Installed `wget` and `unzip`

<img width="390" height="218" alt="image" src="https://github.com/user-attachments/assets/719a41d6-9761-45a2-8799-949c70a1d764" />

Manually installed the latest version of Terraform directly from the Hashicorp site/

<img width="505" height="251" alt="image" src="https://github.com/user-attachments/assets/e2e39010-9f6d-4e78-b708-f9d1e7958f5f" />

Version installed: `1.5.7`


### Task 2: Create your working directory

<img width="219" height="49" alt="image" src="https://github.com/user-attachments/assets/2238ad36-25d7-4933-800c-957e6355017f" />

### Task 3: Bring in your credentials

<img width="481" height="45" alt="image" src="https://github.com/user-attachments/assets/9d9fba9c-5960-4b49-b13f-5b5395ac6cf3" />

---

## Part 2 – Configure the Provider

### Task 4: Create lab7.tf

Created `~/terraform/lab7.tf`

<img width="324" height="147" alt="image" src="https://github.com/user-attachments/assets/bec35c9a-ab9d-40f6-a1ed-1577b2f7254e" />


Notes:

---

## Part 3 – Initialise the Project

### Task 5: Source your credentials and initialise

Sourced my `openrc.sh` script and ran the `terraform init` command

<img width="455" height="151" alt="image" src="https://github.com/user-attachments/assets/aff9b107-7d9e-40e2-932f-e60ac00152ea" />

### Task 6: See what init actually created

<img width="349" height="85" alt="image" src="https://github.com/user-attachments/assets/4b5af600-52c7-4596-8bae-556e1f448c6d" />

---

## Part 4 – Define a Compute Instance

### Task 7: Find your own image and flavor IDs

Installed the OpenStack CLI using the following command:

```bash
sudo apt install python3-openstackclient  
```

<img width="489" height="479" alt="image" src="https://github.com/user-attachments/assets/8025e193-e671-4354-a307-7b1e0a4f91cd" />

Listed images using:

```bash
openstack image list | grep -i ubuntu-20.04
```

<img width="616" height="281" alt="image" src="https://github.com/user-attachments/assets/0c3f687e-fc45-4029-8047-2ae897c140fa" />

Listed `c1.c1r1` flavors using:
```bash
openstack flavor list | grep c1.c1r1
```

<img width="532" height="27" alt="image" src="https://github.com/user-attachments/assets/9fa1c52a-d415-4d77-834a-8d93b9cef658" />


Image ID: b5b590b4-cf98-45fd-b44a-257181fcfad7
Flavor ID: 99fb31cc-fdad-4636-b12b-b1e23e84fb25

### Task 8: Add a compute instance resource

<img width="330" height="273" alt="image" src="https://github.com/user-attachments/assets/f5169f47-20a6-440e-861f-6fa3c5021d4b" />
---

## Part 5 – Plan, Apply, and Verify

### Task 9: Preview the change

Formatted and validated the config

<img width="230" height="48" alt="image" src="https://github.com/user-attachments/assets/94303f50-eb77-47b0-bc03-29fd095c3e39" />

Performed a dry-run of what Terraform was going to apply

<img width="363" height="440" alt="image" src="https://github.com/user-attachments/assets/65601882-f202-44ce-b82b-1c031eab3b7a" />


### Task 10: Apply the configuration

Used the `terraform apply` command to apply the config

<img width="601" height="298" alt="image" src="https://github.com/user-attachments/assets/78d58562-25e1-49a7-9922-c7fe6a86d26d" />

Listed the OpenStack servers using `openstack server list`

<img width="717" height="120" alt="image" src="https://github.com/user-attachments/assets/2e319e72-8953-4427-b6f3-9b45b6965eb5" />


### Task 11: Re-run apply and observe the no-op

<img width="632" height="91" alt="image" src="https://github.com/user-attachments/assets/0ac23d5b-49b0-48c1-b7fd-839a794d9c7b" />

---

## Part 6 – Clean Up

### Task 12: Destroy everything Terraform created

I used the command: `terraform destroy` to destroy the items created by the config

<img width="703" height="438" alt="image" src="https://github.com/user-attachments/assets/a8c799c2-a403-4b6d-b269-57ba7329eb38" />


### Task 13: Verify it is gone

Verified my `batcsg1-tf` resource was deleted

<img width="741" height="117" alt="image" src="https://github.com/user-attachments/assets/aaf7e69d-9d1b-483b-bf27-3f6252db8732" />


---

## Wrap-up and Reflection

**1. Using this lab and Lab 6.1 as concrete examples, contrast declarative and imperative infrastructure management in your own words.**

In Lab 6.1, you issued commands imperatively: `openstack server create ...`, step by step, telling the system exactly what actions to take in what order. You're responsible for knowing the current state and figuring out what commands get you to the desired end state.

In Terraform, you declare the *end state* — "there should be an instance with this name, this image, this flavor" — and Terraform's provider works out what API calls are needed to get there. You don't tell it to "create"; you describe what should exist, and it diffs that against `terraform.tfstate` to decide what to do. Re-running `terraform apply` with no changes does nothing; re-running the same `openstack server create` command creates a second instance.

**2. What is `terraform.tfstate` for, and what would happen if you deleted your instance manually through the dashboard and then ran `terraform apply` again?**

`terraform.tfstate` is Terraform's record of what it believes exists in the real world — resource IDs, attributes, metadata — mapped back to your `.tf` configuration. It's how Terraform knows what to diff against instead of querying and re-deriving everything on every run.

If you delete the instance through the dashboard and then run `terraform apply`, Terraform's state still says the instance exists. On `apply` (or `plan`), Terraform refreshes state by checking the actual cloud — finds the instance is gone — and marks it for recreation. It'll then recreate a new instance with a new ID to match the declared config. The state file itself doesn't self-correct until Terraform talks to the API again.

**3. Why did this lab require you to look up your own image and flavor IDs instead of reusing fixed values?**

Image and flavor IDs aren't portable — they're UUIDs generated per-cloud-tenant (and sometimes per-region) by OpenStack, not stable names shared across environments or students. A fixed value hardcoded from someone else's environment, or from a previous lab, would point to a resource that doesn't exist (or exists as something different) in your project. This also mirrors real practice: infrastructure code is rarely fully portable across environments without parameterizing values that are environment-specific (IDs, quotas, network names).

**4. How is `terraform destroy` different from running `openstack server delete` by hand, given that both remove the same VM?**

Both remove the VM, but `terraform destroy` also updates `terraform.tfstate` to reflect that the resource no longer exists, keeping Terraform's model of the world in sync. `openstack server delete` only performs the API action — Terraform's state still thinks the instance is present, so the next `plan`/`apply` will detect drift and try to recreate it. `terraform destroy` is state-aware; manual deletion bypasses and desyncs the state.

---

## Discussion

**The introduction predicted no tool would fully hide the differences between cloud platforms. Where did that show up concretely in this lab?**

In the provider block and resource arguments themselves — `openstack_compute_instance_v2`, `network { name = "private-net" }`, `security_groups`, `key_pair` — these are OpenStack-specific resource types and attribute names, not generic cloud concepts. Terraform's HCL syntax is uniform across providers, but the actual schema (what a "compute instance" resource needs) is written by and specific to the OpenStack provider. Switching to AWS or Azure means learning a different resource schema entirely, even though the *language* (HCL) and workflow (`init`/`plan`/`apply`) stay the same. The abstraction is at the tooling/workflow layer, not the infrastructure-concept layer.

**You have now managed OpenStack four ways: dashboard, CLI, SDK, and Terraform. For a real production team, what would decide which of these is the right tool for a given task?**

- **Dashboard**: one-off exploration, debugging, visual inspection — not repeatable or auditable.
- **CLI**: quick manual tasks, scripting simple automation, troubleshooting.
- **SDK**: custom application logic that needs to provision or query infrastructure programmatically as part of a larger system (e.g., a self-service portal).
- **Terraform (IaC)**: anything that needs to be repeatable, version-controlled, reviewed, and consistent across environments — i.e., most real production infrastructure.

The deciding factors are usually: does this need to be repeated identically, does it need an audit trail/code review, does it need to be torn down and rebuilt reliably, and does more than one person need to understand and modify it.

**A Terraform state file can contain sensitive values belonging to the resources it manages, not just their IDs. What extra care would a real team need around storing and sharing that file, compared to sharing the `.tf` configuration itself?**

The `.tf` files are just configuration — safe to commit to a public repo, since they describe intent, not live data. `terraform.tfstate`, though, can contain resource attributes in plaintext, including things like generated passwords, private IPs, connection strings, or other sensitive attributes pulled from the provider — depending on the resources involved. A real team would need to:

- Never commit `.tfstate` to version control (add it to `.gitignore`).
- Use a remote backend with encryption at rest (e.g., encrypted S3/Swift bucket, Terraform Cloud) instead of local files.
- Restrict read access to the state via IAM/ACLs, since read access to state can be equivalent to read access to secrets.
- Use state locking (to prevent concurrent corruption) and consider `sensitive = true` markings plus a secrets manager for genuinely sensitive values rather than letting them land in state at all.

---

### References
- https://www.terraform.io/language — writing Terraform configurations
- https://www.terraform.io/cli — the Terraform CLI
