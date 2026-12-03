# MIT-Tab Terraform

An attempt to port the logic from https://github.com/MIT-Tab/mittab-deploy into
terraform

This is still an experiment and is not currently being used

## Post-quantum readiness

If this experiment is revived, replace the legacy Ubuntu 18.04-era droplet
image and verify hybrid SSH key exchange on the client and server. The
provisioner's SSH implementation must negotiate a hybrid group itself. A
successful OpenSSH test on the same machine only verifies the OpenSSH client.
Use a disposable droplet for the first proof of provisioning and teardown.
See the [APDA post-quantum migration inventory](https://github.com/APDA-Tech-Committee/.github/blob/main/security/post-quantum-migration.md).
