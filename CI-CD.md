# Jenkins
## Settings
### CI/CD
1. Manage Jenkins
    1. Manage Users > Create builder user
    2. Manage Credentials > System > Global credentials (unrestricted) > Add User with password creds
2. Project Configure
    1. Source Code Management
    2. Select Git, enter project URL, select user creds and enter branch

# GitLab
## Settings
### CI/CD
#### With Jenkins
1. Create build user
2. Add this user to projects and get >= read rights
3. Go to target project > Integrations
4. Select Jenkins
4. Fill needed fields and test connection

## Some useful info
### Integrations VS WebHooks
* Integrations is preffered - it's ready WebHooks out from box
* WebHooks - custom requests to user's services

# Troubleshooting
## GitLab Integrations
### With Jenkins
#### Validation failed Error
The reason is that the Jenkins URL points to the same IP address which GitLab is using.

Such webhooks are forbidden by default and can be enabled in the GitLab settings
Admin → Settings → Network → Outbound Requests → Allow requests to the local network from hooks and services.

.? PROFIT