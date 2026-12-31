# Fieldnotes — DevOps Learning Lab

A beginner-friendly, static learning site about DevOps fundamentals. It includes a learning path, plain-language glossary, interactive command simulator, and a short knowledge check.

## Run locally

Open `index.html` in a modern web browser. No build step, dependencies, server, or account is required.

The command practice area is an in-page simulator: it explains selected Linux, Git, Docker, CI/CD, Terraform, Kubernetes, and Ansible examples and does not execute commands on your computer.

## Deploy to EC2

The GitHub Actions workflow in `.github/workflows/deploy.yml` deploys the static site to your EC2 instance whenever code is pushed to `main`. You can also start it manually from the repository's **Actions** tab.

Add these repository secrets under **Settings → Secrets and variables → Actions**:

- `EC2_HOST`: the instance's public DNS name or IP address.
- `EC2_USER`: the SSH user for the instance (for example, `ubuntu` or `ec2-user`).
- `EC2_SSH_KEY`: the private SSH key for that user. Add the matching public key to that user's `~/.ssh/authorized_keys` on EC2.
- `EC2_KNOWN_HOSTS`: the verified host-key entry for the instance, in `known_hosts` format. Verify the host-key fingerprint through a trusted channel before saving it; do not rely on an unverified `ssh-keyscan` result.
- `EC2_DEPLOY_PATH`: an existing, absolute directory served by your web server (for example, `/var/www/html`).

The SSH user must be able to write to the deploy directory. The workflow synchronizes the repository contents there and removes remote files that are no longer present, so use a dedicated directory. Ensure EC2's SSH port (22) is reachable from your GitHub Actions runner; for tighter network controls, use a self-hosted runner in the same network or otherwise restrict access to trusted runner addresses.
