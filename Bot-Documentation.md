## Introduction
Rocket is a Slack integration that manages Launch Pad teams across GitHub and our website.

## Standard Commands
Each Slack user can update their personal information with Rocket.

To get help using commands use 

```
@rocket help
```
 
To get help using a specific command use 

```
@rocket help --command=`set`
```

### Options

Pass options with --&lt;myoption&gt;=\`&lt;value&gt;\`

```
@rocket set --name=`Bruno Bachmann`
```

### Arguments

Pass arguments normally as you would in a command like

```
@rocket view-user @bfbachmann
```