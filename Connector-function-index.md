The below operations have been implemented as individual functions in the Linx sample.

The index is organized according to the [GitHub REST API reference](https://docs.github.com/en/rest/reference) which matches that of the Linx Solution. For more information about the specific organizing of functions and the general Solution Explorer structure, take a look at the [wiki page](https://github.com/linx-software/github-api-connectors/wiki/Solution-structure).

The table contains the name of the request/function in readable format with a link to the GitHub REST API reference page for each request. 

If there are specific GitHub API operations that you would like to see implemented in the sample, contact [support@linx.software](mailto:support@linx.software).


---

## Apps

The GitHub Apps API enables you to get high-level information about a GitHub App as well as specific information about installations of the app. 
| Operation | Description|
| --- | ---  | 
| [__OAuth Apps__](https://docs.github.com/en/rest/reference/apps#oauth-applications-api) | You can use this API to manage the OAuth tokens an OAuth application uses to access people's GitHub accounts. |
| [Check a token](https://docs.github.com/en/rest/reference/apps#check-a-token) | Retrieve details of the current access token. |
| [Delete an app authorization](https://docs.github.com/en/rest/reference/apps#delete-an-app-authorization) | OAuth application owners can revoke a grant for their OAuth application and a specific user. |
| [Reset a token](https://docs.github.com/en/rest/reference/apps#reset-a-token) | OAuth applications can use this API method to reset a valid OAuth token without end-user involvement. |

---

## Codes of Conduct

You can use the Codes of Conduct API to retrieve information about a repository's code of conduct.
| Operation | Description|
| --- | ---  | 
| [Get all codes of conduct](https://docs.github.com/en/rest/reference/codes-of-conduct#get-all-codes-of-conduct) | Get all codes of conducts. |
| [Get a code of conduct](https://docs.github.com/en/rest/reference/codes-of-conduct#get-a-code-of-conduct) | Retrieves the details of a CoC for a `key` i.e. "citizen_code_of_conduct". |
| [Get the code of conduct for a repository](https://docs.github.com/en/rest/reference/codes-of-conduct#get-the-code-of-conduct-for-a-repository) | Returns the contents of the repository's code of conduct file, if one is detected. |


---

## Emojis
| Operation | Description|
| --- | ---  | 
| [Get emojis](https://docs.github.com/en/rest/reference/emojis#get-emojis) | Lists all the emojis available to use on GitHub. |

---
## Licenses

The Licenses API lets you to retrieve popular open source licenses and information about a particular project's license file.

| Operation | Description|
| --- | ---  | 
| [Get all commonly used licenses](https://docs.github.com/en/rest/reference/licenses#get-all-commonly-used-licenses) | Get commonly used licenses across GitHub. |
| [Get a license](https://docs.github.com/en/rest/reference/licenses#get-a-license) | Gets the details of a license for a `key` i.e. "mit". |
| [Get the license for a repository](https://docs.github.com/en/rest/reference/licenses#get-the-license-for-a-repository) | This method returns the contents of the repository's license file, if one is detected. |


---

## Markdown

The Markdown API enables you to render a markdown document as an HTML page or as raw text.
| Operation | Description|
| --- | ---  | 
| [Render a Markdown document](https://docs.github.com/en/rest/reference/markdown#render-a-markdown-document) | Render mardown text as HTML. |
| [Render a Markdown document in raw mode](https://docs.github.com/en/rest/reference/markdown#render-a-markdown-document-in-raw-mode) | Render raw text as HTML. |

---

## Meta

The Meta API returns meta information about GitHub including the IP addresses of GitHub services.
| Operation | Description|
| --- | ---  | 
|[GitHub API Root](https://docs.github.com/en/rest/reference/meta#github-api-root) | Get Hypermedia links to resources accessible in GitHub's REST API. |
| [Get GitHub meta information](https://docs.github.com/en/rest/reference/meta#get-github-meta-information) | Returns meta information about GitHub, including a list of GitHub's IP addresses. | 
| [Get Octocat](https://docs.github.com/en/rest/reference/meta#get-octocat) | Get the octocat as ASCII art. |
| [Get the Zen of GitHub](https://docs.github.com/en/rest/reference/meta#get-the-zen-of-github) | Get a random sentence from the Zen of GitHub. |

---

## Organizations

The Organizations API gives you access to control and manage all your GitHub organizations.
| Operation | Description|
| --- | ---  | 
| [__Orgs__](https://docs.github.com/en/rest/reference/orgs)
| [List organizations](https://docs.github.com/en/rest/reference/orgs#list-organizations) | Lists all organizations, in the order that they were created on GitHub. |
| [Get an organization](https://docs.github.com/en/rest/reference/orgs#get-an-organization) | Get the details of a specified GitHub org. |
| [List app installations for an organization](https://docs.github.com/en/rest/reference/orgs#list-app-installations-for-an-organization) | Lists all GitHub Apps in an organization. |
| [List organizations for the authenticated user](https://docs.github.com/en/rest/reference/orgs#list-organizations-for-the-authenticated-user) | List organizations for the authenticated user. |
| [List organizations for a user](https://docs.github.com/en/rest/reference/orgs#list-organizations-for-a-user) | List public organization memberships for the specified user. |
| [__Members__](https://docs.github.com/en/rest/reference/orgs#members)
| [Create an organization invitation](https://docs.github.com/en/rest/reference/orgs#create-an-organization-invitation) | Invite people to an organization by using their GitHub user ID or their email address. |
| [List organization members](https://docs.github.com/en/rest/reference/orgs#list-organization-members) | List all users who are members of an organization. |



---

## Projects

The Projects API lets you to create, list, update, delete and customize projects in a repository.
| Operation | Description|
| --- | ---  |
| [__Projects__](https://docs.github.com/en/rest/reference/projects) | 
| [List organization projects](https://docs.github.com/en/rest/reference/projects#list-organization-projects) | Lists the projects in an organization.   |
| [Get a project](https://docs.github.com/en/rest/reference/projects#get-a-project) | Gets a project by its `id`. |
| [Update a project](https://docs.github.com/en/rest/reference/projects#update-a-project) | Updates a project board's information. |
| [Delete a project](https://docs.github.com/en/rest/reference/projects#delete-a-project) | Deletes a project board. |
| [List repository projects](https://docs.github.com/en/rest/reference/projects#list-repository-projects) | Lists the projects in a repository. |
| [Create a repository project](https://docs.github.com/en/rest/reference/projects#create-a-repository-project) | Creates a repository project board. |
| [Create a user project](https://docs.github.com/en/rest/reference/projects#create-a-user-project) | Create a project board for a user. |
| [List user projects](https://docs.github.com/en/rest/reference/projects#list-user-projects) | List a user's project boards. |
| [__Cards__](https://docs.github.com/en/rest/reference/projects#cards) | 
| [Get a project card](https://docs.github.com/en/rest/reference/projects#get-a-project-card) | Gets the details of card in a project column. |
| [Update an existing project card](https://docs.github.com/en/rest/reference/projects#update-an-existing-project-card) | Updates the details of card in a project column. |
| [Delete a project card](https://docs.github.com/en/rest/reference/projects#delete-a-project-card) | Removes a card from a project. |
| [Move a project card](https://docs.github.com/en/rest/reference/projects#move-a-project-card) | Moves a card to a differnt column in the project. |
| [List project cards](https://docs.github.com/en/rest/reference/projects#list-project-cards) | Lists all the cards in a project column. |
| [Create a project card](https://docs.github.com/en/rest/reference/projects#create-a-project-card) | Creates a new card in a project. |
| [__Collaborators__](https://docs.github.com/en/rest/reference/projects#collaborators) |
| [List project collaborators](https://docs.github.com/en/rest/reference/projects#list-project-collaborators) | Lists the collaborators for an organization project. |
| [Add project collaborator](https://docs.github.com/en/rest/reference/projects#add-project-collaborator) | Adds a collaborator to an organization project and sets their permission level. |
| [Remove user as a collaborator](https://docs.github.com/en/rest/reference/projects#remove-user-as-a-collaborator) | Removes a collaborator from an organization project. You must be an organization owner or a project admin to remove a collaborator. |
| [Get project permission for a user](https://docs.github.com/en/rest/reference/projects#get-project-permission-for-a-user) | Returns the collaborator's permission level for an organization project. |
| [__Columns__](https://docs.github.com/en/rest/reference/projects#columns) | 
| [Get a project column](https://docs.github.com/en/rest/reference/projects#get-a-project-column) | Returns the details of a project column. |
| [Update an existing project column](https://docs.github.com/en/rest/reference/projects#update-an-existing-project-column) | Updates an existing project column. |
| [Delete a project column](https://docs.github.com/en/rest/reference/projects#delete-a-project-column) | Removes the specified column from the project. |
| [Move a project column](https://docs.github.com/en/rest/reference/projects#move-a-project-column) | Moves a column into a new position in the project. |
| [List project columns](https://docs.github.com/en/rest/reference/projects#list-project-columns) | Lists all the columns in a project. |
| [Create a project column](https://docs.github.com/en/rest/reference/projects#create-a-project-column) | Creates a new column in a project. |

---
## Rate limit

With the Rate Limit API, you can check the current rate limit status of various REST APIs.

| Operation | Description|
| --- | ---  |
| [Get rate limit status for the authenticated user](https://docs.github.com/en/rest/reference/rate-limit#get-rate-limit-status-for-the-authenticated-user) | Get the current API request limit for the authenticated user.
---

## Repositories

The Repos API allows you to create, manage and control the workflow of public and private GitHub respositories.

| Operation | Description|
| --- | ---  | 
| [__Repos__](https://docs.github.com/en/rest/reference/repos)
| [List organization repositories](https://docs.github.com/en/rest/reference/repos#list-organization-repositories) | Lists repositories for the specified organization.|
| [Create an organization repository](https://docs.github.com/en/rest/reference/repos#create-an-organization-repository) | Creates a new repository in the specified organization. The authenticated user must be a member of the organization. |
| [Get a repository](https://docs.github.com/en/rest/reference/repos#get-a-repository) | Get the details of repository. |
| [Update a repository](https://docs.github.com/en/rest/reference/repos#update-a-repository) | Update the details of repository. |
| [Delete a repository](https://docs.github.com/en/rest/reference/repos#delete-a-repository) | Deletes a repository. |
| [List repository contributors](https://docs.github.com/en/rest/reference/repos#list-repository-contributors) | Lists contributors to the specified repository. |
| [Create a repository using a template](https://docs.github.com/en/rest/reference/repos#create-a-repository-using-a-template) | Creates a new repository using a repository template. |
| [List public repositories](https://docs.github.com/en/rest/reference/repos#list-public-repositories) | Lists all public repositories in the order that they were created since a given ID. |
| [List repositories for the authenticated user](https://docs.github.com/en/rest/reference/repos#list-repositories-for-the-authenticated-user) |Lists repositories that the authenticated user has explicit permission to access. |
[Create a repository for the authenticated user](https://docs.github.com/en/rest/reference/repos#create-a-repository-for-the-authenticated-user) |Creates a new repository for the authenticated user. |
| [List repositories for a user](https://docs.github.com/en/rest/reference/repos#list-repositories-for-a-user) | Lists public repositories for the specified user. Note: For GitHub AE, this endpoint will list internal repositories for the specified user.
| [__Commits__](https://docs.github.com/en/rest/reference/repos#commits) | The Repo Commits API supports listing, viewing, and comparing commits in a repository.  
| [List commits](https://docs.github.com/en/rest/reference/repos#list-commits) | List the 'commit' activity for a repository. |
| [Get a commit](https://docs.github.com/en/rest/reference/repos#get-a-commit) | Returns the contents of a single commit reference. You must have read access for the repository to use this endpoint. |
| [__Community__](https://docs.github.com/en/rest/reference/repos#community) | 
| [Get community profile metrics](https://docs.github.com/en/rest/reference/repos#get-community-profile-metrics) | Return all community profile metrics for a repo. |
| [__Contents__](https://docs.github.com/en/rest/reference/repos#contents) |  These API endpoints let you create, modify, and delete Base64 encoded content in a repository. To request the raw format or rendered HTML (when supported), use custom media types for repository contents. |
| [Get repository content](https://docs.github.com/en/rest/reference/repos#get-repository-content) | Gets the contents of a file or directory in a repository. |
| [Get a repository README](https://docs.github.com/en/rest/reference/repos#get-a-repository-readme) | Gets the preferred README file details for a repository. |
|[Download a repository archive (zip)](https://docs.github.com/en/rest/reference/repos#download-a-repository-archive-zip) | Download repository contents and write them to a local archive (.zip). |
| [__Statistics__](https://docs.github.com/en/rest/reference/repos#statistics) |  The Repository Statistics API allows you to fetch the data that GitHub uses for visualizing different types of repository activity. |
| [Get the weekly commit activity](https://docs.github.com/en/rest/reference/repos#get-the-weekly-commit-activity) | Returns a weekly aggregate of the number of additions and deletions pushed to a repository. |
| [__Traffic__](https://docs.github.com/en/rest/reference/repos#traffic) |  The Traffic API provides access to the information provided in your repository graph. |
| [Get repository clones](https://docs.github.com/en/rest/reference/repos#get-repository-clones) | Get the total number of clones and breakdown per day or week for the last 14 days.  |
| [Get top referral paths](https://docs.github.com/en/rest/reference/repos#get-top-referral-paths) | Get the top 10 popular contents over the last 14 days. |
| [Get top referral sources](https://docs.github.com/en/rest/reference/repos#get-top-referral-sources) | Get the top 10 referrers over the last 14 days. |
| [Get page views](https://docs.github.com/en/rest/reference/repos#get-page-views) | Get the total number of views and breakdown per day or week for the last 14 days. |

---

## Users

The Users API allows you to get public and private information about the authenticated user.

| Operation | Description|
| --- | ---  | 
| [__Users__](https://docs.github.com/en/rest/reference/users)
| [Get the authenticated user](https://docs.github.com/en/rest/reference/users#get-the-authenticated-user) |Returns the public and private profile information of the authenticated user. |

