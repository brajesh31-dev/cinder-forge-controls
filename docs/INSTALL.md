# Installation

## Direct browser use

Save one JS module locally and load it using a module script. No build step, dependencies or extra assets are needed.

```html
<script type="module" src="./forge-anvil-switch.js"></script>
<forge-anvil-switch name="enabled"></forge-anvil-switch>
```

Serve your HTML and JS with any static HTTP server. Use the actual [form API](API.md) for values and reset behavior.

## GitHub Packages

After a version is published, configure your own scoped registry. Authenticate if required by GitHub using its documented npm registry login; never commit access tokens.

```ini
@brajesh31-dev:registry=https://npm.pkg.github.com
```
```sh
npm install @brajesh31-dev/forge-anvil-switch
npm install @brajesh31-dev/cinder-forge-controls
```

Choose either the individual package import or the relevant umbrella subpath. Both contain the same source module. See [all commands](COMMANDS.md).

## Release archives

Download the chosen .tgz from the GitHub release after its availability is verified. Compare it with SHA256SUMS before installing via npm using the local archive path. Public npmjs publishing is not part of this release.
