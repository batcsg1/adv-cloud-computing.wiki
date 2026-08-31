## Part 1 – Install Terraform and Prepare Your Credentials

### Task 1: Install Terraform
- [ ] `terraform -version` confirmed working

Version installed:

### Task 2: Create your working directory
- [ ] `~/terraform` created

### Task 3: Bring in your credentials
- [ ] `clouds.yaml` copied into `~/terraform/`
- [ ] OpenStack RC file confirmed present
- [ ] Permissions locked down (`chmod 600 ~/terraform/clouds.yaml`)

**Checkpoint:** `terraform -version` succeeds, and `ls ~/terraform` shows `clouds.yaml` present.
- [ ] Verified

---

## Part 2 – Configure the Provider

### Task 4: Create lab7.tf
- [ ] `lab7.tf` created with `terraform` and `provider "openstack"` blocks
- [ ] `cloud` value matches the entry name in `clouds.yaml`

Notes:

---

## Part 3 – Initialise the Project

### Task 5: Source your credentials and initialise
- [ ] `source ~/*openrc.sh` run
- [ ] `terraform init` completed successfully

### Task 6: See what init actually created
- [ ] `.terraform/` present
- [ ] `.terraform.lock.hcl` present

**Checkpoint:** `terraform init` completes with "Terraform has been successfully initialized!", and `.terraform/` exists.
- [ ] Verified

---

## Part 4 – Define a Compute Instance

### Task 7: Find your own image and flavor IDs
- [ ] `openstack image list | grep -i ubuntu-20.04` run
- [ ] `openstack flavor list | grep c1.c1r1` run

Image ID:
Flavor ID:

### Task 8: Add a compute instance resource
- [ ] `openstack_compute_instance_v2` resource block appended to `lab7.tf`
- [ ] `terraform fmt` run
- [ ] `terraform validate` run — no errors

---

## Part 5 – Plan, Apply, and Verify

### Task 9: Preview the change
- [ ] `terraform plan` run
- [ ] `Plan:` line with `+` (create) observed

### Task 10: Apply the configuration
- [ ] `terraform apply` run, confirmed with `yes`
- [ ] Instance verified via `openstack server list` or dashboard

### Task 11: Re-run apply and observe the no-op
- [ ] Second `terraform apply` run
- [ ] "No changes" reported

**Checkpoint:** `openstack server list` shows `<username>-tf` as ACTIVE, and a second `terraform apply` reports no changes.
- [ ] Verified

---

## Part 6 – Clean Up

### Task 12: Destroy everything Terraform created
- [ ] `terraform destroy` run, confirmed with `yes`

### Task 13: Verify it is gone
- [ ] `openstack server list` confirms instance no longer present

**Checkpoint:** `openstack server list` no longer shows any Terraform-created instance, matching the confirmation message printed by destroy.
- [ ] Verified

---

## Stretch Goals (optional)

- [ ] 1. Add a floating IP declaratively (`openstack_networking_floatingip_v2`, `openstack_compute_floatingip_associate_v2`)
- [ ] 2. Parameterise configuration into `variables.tf`
- [ ] 3. Add an `output` block printing the instance's access IPv4 address

---

## Wrap-up and Reflection

1. **Using this lab and Lab 6.1 as concrete examples, contrast declarative and imperative infrastructure management in your own words.**



2. **What is `terraform.tfstate` for, and what would happen if you deleted your instance manually through the dashboard and then ran `terraform apply` again?**



3. **Why did this lab require you to look up your own image and flavor IDs instead of reusing fixed values?**



4. **How is `terraform destroy` different from running `openstack server delete` by hand, given that both remove the same VM?**



---

## Discussion

- **The introduction predicted no tool would fully hide the differences between cloud platforms. Where did that show up concretely in this lab?**



- **You have now managed OpenStack four ways: dashboard, CLI, SDK, and Terraform. For a real production team, what would decide which of these is the right tool for a given task?**



- **A Terraform state file can contain sensitive values belonging to the resources it manages, not just their IDs. What extra care would a real team need around storing and sharing that file, compared to sharing the `.tf` configuration itself?**



---

### References
- https://www.terraform.io/language — writing Terraform configurations
- https://www.terraform.io/cli — the Terraform CLI