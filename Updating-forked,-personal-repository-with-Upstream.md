# Syncing Fork with Upstream in GitKraken

## Add Upstream Remote (If Not Added)
  - Open your repository in GitKraken.
  - Go to the Remotes pane on the left sidebar.
  - If the upstream remote is not listed, click Add Remote.
  - Enter the upstream repository URL and name it upstream.

## Fetch Upstream Changes
  - In the Remotes pane, right-click on upstream and select Fetch upstream.
  - This fetches the latest commits from the upstream repository.

## Merge or Rebase Upstream Branches
 - Go to your local branch (e.g., main or master) in the central graph view.
 - Right-click your local branch and select Merge upstream/main into main (or the corresponding upstream branch).
 - Alternatively, choose Rebase main onto upstream/main if you prefer a linear history.
 - Resolve conflicts if GitKraken shows any conflict dialogs.

## Push to Your Fork
 - After merging or rebasing, click the Push button on the top toolbar to push changes to your fork on GitHub (origin).