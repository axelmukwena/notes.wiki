Referenced resource: https://dev.to/gulshansaini/how-to-disable-prettier-in-vscode-for-a-specific-project-2a48

On Windows/Linux - File > Preferences > Settings
On macOS - Code > Preferences > Settings

Search for `Prettier:Require Config` and make sure it is *checked*

- So how does this work?

By turning on this option, Prettier will only work for the projects having a valid `.prettierrc` file. A valid `.prettierrc` could be as simple as having just opening and closing curly braces as follows

```javascript
{}
```
