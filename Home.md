# APCS Curriculum Notes

## Word Conversion
1. Hoist all content out of text boxes
2. Fix all text floats for tables
3. Fix anything else that's easy, like globs of carriage returns

## Pandoc
- [[Pandoc Conversion]]
- [Pandoc Home Page](http://pandoc.org/)
- [Install Pandoc](http://pandoc.org/installing.html)
- [Pandoc Manual](http://pandoc.org/MANUAL.html)

## GitHub Organization/GitBook Organization Integration
### Creating a GitBook Organizaion
1. Log into GitBook account that will become the owner of the GitBook Organization (TEALS-IntroCS).
2. Navigate to "Account Settings" by clicking the down arrow in the upper right hand side of the main page.
3. On the right hand side of Account Settings page your account name will appear on the right, click your account name and then click the "+ New Organization" (TEALSK12).
4. For GitBook organizations with public books, the organization is free.  For private books, there is a Startup plan of $49/month for 10 private books.  Since the AP CS A will be a private book while in development, the TEALSK12 GitBook has a Startup plan.
5. On next page invite team members to the organization.  This can not need to be done at this time but it's convenient.
6. After creating an organization, you will see the organization as one of the options under your account name on the upper right.

### Linking GitBook Organizaion to GitHub Organization
0. [GitBook instructions for individual accounts without an Organization](https://help.gitbook.com/github/can-i-host-on-github.html)
1. Link GitBook account to GitHub account with admin access to the GitHub Organization.  This required inviting TEALS-IntroCS GitHub as a member with admin access to the TEALSK12 GitHub organization.  The TEALS-IntroCS GitHub was already linked to the TEALS-IntroCS GitBook.
2. Install the integration in the GitBook organization with the GitHub organization TEALSK12.  Log into the GitBook account with access to the GitBook Organization.  Under "Account Settings".  Select the TEALSK12 organization.  Select "GitHub" on the right menu.  Click "Integration" and select the Organization and click Install Iteration.

Note that only one (1) GitBook organization and be linked to the GitHub organization or a error will occur.  Unlink the organization you no longer want linked to the GitBook organization if this happens.

3. When creating a New Book, click the down arrow and select "GITHUB".  The right side drop down will be populated with the repositories available to the account specified in the GitBook Organization integration.  Select the appropriate repository from the list.