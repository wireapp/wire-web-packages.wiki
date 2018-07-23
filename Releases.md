## Create major release

If you want to create a major release which increases the version number by 1 (ex. from v1.x to v2.x), then you need to **include the word "breaking"** into your commit message and you need to **have a project specified** (which gets the version bump) in your commit message.

**Good example**

> refactor(core): Change import structure (Breaking) (#1234)

**Bad examples**

> refactor: Change import structure (Breaking) (#1234)

> refactor(core): Change import structure (#1234)