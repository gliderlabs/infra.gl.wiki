## March 11, 2007 

While trying to automate `kops update cluster` in CI, I had to find a way to make sure the config in `manifold/cluster` refers to the current/active infrastructure since it needs to be kept in sync with the `kops` managed config in S3. I decided to go by the "network ID" in `config`, which is the VPC ID. I checked it manually to see if I needed to pull and it was different from what I saw in the AWS console. I pulled and it was still different. I decided something must be wrong, so I decided to `taint` the VPC resource. 

It turns out AWS console had me log in again and when brought back to the VPC page, it had not switched back to the manifold role, so I was looking at a different account. The role switching comes with some really weird UX bugs. As another example, if looking at a specific AWS resource, and you decide to switch roles, you're taken to a 404 because that resource won't exist in the switched to account. 

It was too late, though, I had already done a Terraform apply. It initially failed because I forgot to source `.env` which I had the right `TF_VAR` variables set for the Kubernetes local-provisioner command to work. Luckily you can just run again. However, this time it ran, but the `null_resource.cluster_ready` resource did not run, letting `null_resource.cluster_setup` run immediately after `null_resource.cluster`, meaning right after `kops create cluster`, which will fail because it won't be ready yet. I'm not sure why the ready resource didn't get run, but again, luckily, I can just run it again. I'm not sure this case needs to be resolved since an operator would know how to handle (re-run), and it shouldn't happen in the normal automated CI workflow.

However, good to note down this behavior. 

-progrium

***

It turns out `aws s3 sync` was not properly replacing cluster config files because they were the same file size. This is because the main differences would be the same length (VPC ID for example). So even after a `make pull`, the VPC ID would be wrong. Using `--exact-timestamps` does fix this, so the `make pull` task has been updated.

-progrium