# Jenkins

# GitLab

# Troubleshooting
## GitLab Integrations
### Jenkins
#### Validation failed
The reason is that the Jenkins URL points to the same IP address which GitLab is using.

Such webhooks are forbidden by default and can be enabled in the GitLab settings
Admin → Settings → Network → Outbound Requests → Allow requests to the local network from hooks and services.

.? PROFIT