**[Join the Caddy Community Forum](https://caddy.community) to chat with other Caddy developers!**

This page describes how to publish your plugin to the [download page](https://caddyserver.com/download) on Caddy's website.

## Before you publish

Use this checklist to make sure your plugin is ready to be published:

- [ ] **My plugin's license is compatible with [Caddy's license](https://github.com/mholt/caddy/blob/master/LICENSE.txt).** GPL and commercial-only licenses are not allowed at this time.

- [ ] **If my plugin adds any directives to the Caddyfile, I've submitted a pull request to the server type's repo to put it in the right order; and that change has been released.** New directives need to be known by the server type so they can be put in the right order. For example, the HTTP server's list of directives is in [httpserver/plugin.go](https://github.com/mholt/caddy/blob/729e4f0239528e1c2ac2f64207aef769564fc697/caddyhttp/httpserver/plugin.go#L434). Once your PR is merged, you should wait until that change is released, because the Download page only makes binaries from release versions. If you publish your plugin before your change is released, your users won't be able to use your directive even if your plugin is plugged in.

- [ ] **Documentation is available in the plugin project's README or website.** Your plugin's documentation is not hosted on the Caddy website; make sure it is easy find, follow, and is accurate and complete. The only documentation for your plugin that goes on the Caddy website is a description and a few examples.

- [ ] **This plugin is in its own repository.** Multiple plugins should not share a repo. This is required for building specific versions of your plugin; if two plugins share a repo but a build requires them at two different versions, that build will be impossible. Technically, two plugins _may_ share a repo, but only if they would never have disjoint versions, and we do not recommend this.

- [ ] **My plugin is generally useful.** Plugins that can be useful to only one or two people are not a good fit for the Caddy website and may be removed.

- [ ] **My plugin and its dependencies do NOT require cgo.** Caddy and plugins are built by disabling cgo to ensure cross-platform compilation.

- [ ] **My plugin's functionality is unique.** The Caddy download page is not an app store or marketplace; we follow the "improve or remove" philosophy.

- [ ] **I have tests for my plugin!** Passing tests are extremely important; your plugin cannot be deployed if it fails tests, and it must have tests. Tests must pass in unprivileged environments and within a reasonable amount of time.

- [ ] **My plugin is safe.** It does not cause harm to the system it is running on, and its code is written with care. (For example, it doesn't delete [all the files](https://github.com/valvesoftware/steam-for-linux/issues/3671) or [destroy root](https://github.com/systemd/systemd/issues/5644).)

- [ ] **My plugin does not violate or interfere with Caddy's goals, values, or vision.** In other words, it doesn't spy on users, inject ads, break HTTPS, associate with DRM technology, etc. The plugin must be in the best interest of Caddy and its users.

- [ ] **I agree to actively maintain my plugin.** This means that any issues or pull requests are responded to within a reasonable amount of time by project owner(s) or collaborator(s), that security fixes are applied as soon as possible, that fixes/updates are deployed on occasion, and that the package effectively remains in a stable, working state.

_Distribution on the Caddy website does not imply endorsement by the Caddy project or its author, maintainers, or contributors. Users assume all risks and you, the developer, are responsible for updates, security, and maintaining your own code. Plugins may be removed by the Caddy maintainers if they do not meet this criteria or for any other reason._

## Listing your plugin

1. If you haven't already, [create a Developer Portal account](https://caddyserver.com/account/register). Verify your email address, then log in.

2. Click "Register Plugin":
<img src="https://i.imgur.com/WwGrGoA.png" width="200">

3. Follow the instructions for each field. **Note:** Put each plugin in its own repository; versioning becomes difficult/impossible if different plugins are in the same repository.

4. Click "Next". Your repo will be downloaded in an attempt to find the plugin you are publishing. Select it in the list.

5. Fill out the rest of the fields; a good description and examples are vital to the success of your plugin! Make the first sentence of the description really count.

6. When you submit the form, your plugin will be deployed. A deploy consists of `go vet` checks, cross-platform build checks, and `go test -race`. Everything must pass before it is available for download, but your plugin will appear on the [docs pages](https://caddyserver.com/docs) immediately.

Deploys take a while, even 10-15 minutes. You will be notified via email (or in your account if you disabled email notifications) with the result of the deploy. Do not deploy again until the current deploy finishes.

## Updating your plugin

At any time, you may log in to the Developer Portal and update your plugin's description, examples, and links. You can also deploy new versions at will. Please keep your plugin up-to-date! Users can see how long ago the last update was. Also please ensure that the examples are concise, useful, informative, and accurate at all times.

**Do not reset the commit history of your repo once it has been published.** The build server will not be able to `git pull` your changes if the commits are not found. There is not currently a way for you to remove the build server's cache of your repo if this happens. If you absolutely have to reset your repository, contact the Caddy maintainers to have them remove the folder on the build server.

Thank you for publishing a plugin! Hope you enjoy being a part of the community.