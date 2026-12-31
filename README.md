# Fieldnotes — DevOps Learning Lab

A beginner-friendly, static learning site about DevOps fundamentals. It includes a learning path, plain-language glossary, interactive command simulator, and a short knowledge check.

## Run locally

Open `index.html` in a modern web browser. No build step, dependencies, server, or account is required.

The command practice area is an in-page simulator: it explains selected Linux, Git, Docker, CI/CD, Terraform, Kubernetes, and Ansible examples and does not execute commands on your computer.

## Deploy to EC2

The GitHub Actions workflow in `.github/workflows/deploy.yml` copies `index.html` to `/var/www/html/` on EC2 (`3.26.55.84`, user `ubuntu`) whenever code is pushed to `main`. You can also start it manually from the repository's **Actions** tab.

Add this repository secret under **Settings → Secrets and variables → Actions**:

- `EC2_SSH_KEY`: the private SSH key for the `ubuntu` user. Add the matching public key to `/home/ubuntu/.ssh/authorized_keys` on EC2.

The workflow retrieves the SSH host key with `ssh-keyscan` at runtime, so no known-hosts secret is needed. This is less secure than pinning a host key: the scan does not independently verify the server's identity. The workflow uses `sudo rsync` to write the file, so `rsync` must be installed on EC2 and `ubuntu` must have passwordless sudo (as on standard Ubuntu EC2 images). Ensure EC2's SSH port (22) is reachable from your GitHub Actions runner; for tighter network controls, use a self-hosted runner in the same network or otherwise restrict access to trusted runner addresses.
