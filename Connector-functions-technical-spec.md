
Listed below are the technical details of each function and the corresponding API Reference documentation on GitHub.

For more details on the Linx solution structure and how to find functionality, view the [Solution structure wiki page](https://github.com/linx-software/github-api-connectors/wiki/Solution-structure).



# Repositories

## Repos

Connectors related to [Repos API](https://docs.github.com/en/rest/reference/repos).

---

### List repositories for an organization



Summary: Returns a list of repositories associated with a GitHub organization.

| ListOrganizationRepositories | | |
| --- | --- | --- | 
| Input parameters: |  |
| `AccessToken` | String | Used for authenticating the HTTP request. |
| `OrganizationName` | String | Used for for the request URL |
| ||
| Results: ||
| `Respositories` | List\<repo> | List of repository details.

[![](https://img.shields.io/badge/GitHub_Docs-API_Reference-white??style=flat-square&logo=github&logoColor=graywhite&labelColor=gray)](https://docs.github.com/en/rest/reference/repos#list-organization-repositories)

---
## Commits
Connectors related to [Repo Commits API](https://docs.github.com/en/rest/reference/repos#commits).

---

### List commits



Summary: Returns a list of repositories associated with a GitHub organization.

| ListCommits | | |
| --- | --- | --- | 
| Input parameters: |  |
| `AccessToken` | String | Used for authenticating the HTTP request. |
| `RepoName` | String | Name of the repository to get the commit history for |
| `RepoName` | String | Name of owner/org of the repo |
| `Since` | DateTime | Date to filter commit activity since |
| `From` | DateTime | Date to filter commit activity up until |
| ||
| Results: ||
| `CommitHistory` | List\<commit> | List of commit details.

[![](https://img.shields.io/badge/GitHub_Docs-API_Reference-white??style=flat-square&logo=github&logoColor=graywhite&labelColor=gray)](https://docs.github.com/en/rest/reference/repos#list-commits)


---

---

# Users

Connectors related to the [Users API](https://docs.github.com/en/rest/reference/users).

---

### Get the details of the authenticated user


Summary: Returns the user details associated with the access token used to authenticate the request.

| GetTheAuthenticatedUser | | |
| --- | --- | --- | 
| Input parameters: |  |
| `AccessToken` | String | Used for authenticating the HTTP request. |
| ||
| Results: ||
| `User` | User | User object containing user related information.

[![](https://img.shields.io/badge/GitHub_Docs-API_Reference-white??style=flat-square&logo=github&logoColor=graywhite&labelColor=gray)](https://docs.github.com/en/rest/reference/users#get-the-authenticated-user)

---