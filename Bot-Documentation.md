## Introduction
Rocket is a Slack integration that manages Launch Pad teams across GitHub and our website.

## Standard Commands
Each Slack user can update their personal information with Rocket.

### Set
Updates a profile field for the message sender. The `field` can be one of `name`, `email`, `github`, `major`, or `position`. `major` should the 4-character faculty code (eg. CPEN, CPSC). `value` should be what you want to set the field to.
```
@rocket set <field> <value>
```

For fields that may be multiple words (`name`, `position`), Rocket will ignore whitespace and take everything after `field` to be the `value`. So this works:
```
@rocket set name Jordan Schalm
```

For fields that should not contain whitespace (`email`, `github`, `major`), Rocket will only take everything up to the next whitespace character. So this will set `major` to `Computer`:
```
@rocket set major Computer Science
```

### Me
Prints the profile of the message sender. Filled fields will be prefixed by a green bar, missing fields will be prefixed by a red bar.
```
@rocket me
```

### View
Prints information about a resource tracked by Rocket, either another user or a team.  
To view users, user their @handle:
```
@rocket view user @davidjulien
```

To view teams, use the name they were given at creation (also the name they have on the website). Just like names and positions in the `set` command, Rocket knows team names can contain whitespace so will take everything after `team` to be the team name:
```
@rocket view team Awesome LP Team
```

### Refresh
Refreshes Rocket's caches. This is a debugging measure for when something isn't working as expected.
```
@rocket refresh
```

## Admin Commands
Admin users have access to some additional commands for creating and managing teams.

### Add Team
Adds a new team to Rocket. This also creates a GitHub team, with the name lowercased and with spaces replaced by dashes. This will create a new team with the name `Awesome LP Team` in Rocket and on the website and the name `awesome-lp-team` on GitHub:
```
@rocket add team Awesome LP Team
```

### Add User To Team
Adds a user to a team. This will add the user to the corresponding GitHub team as well, and will fail if the user hasn't added their GitHub username to their profile. The user will also show up under the team on the website.
```
@rocket add @jordanschalm to Awesome LP Team
```

### Add admin
Gives a user admin privileges.
```
@rocket add admin @sherry
```

### Remove Team
Removes team from Rocket. This removes the corresponding team from GitHub and the website.
```
@rocket remove team Awesome LP Team
```

### Remove User From Team
Removes a user from team. This will remove the user from the corresponding GitHub team and the team on the website as well.
```
@rocket remove @jordanschalm from Awesome LP Team
```

### Remove admin
Revokes admin privileges from a user.
```
@rocket remove admin @sherry
```

## Profile Images
Rocket takes profile pictures from Slack to display on the website. You should be able to update your profile image on the website simply by changing it on Slack. If it doesn't show up on the website right away, try `@rocket refresh`.