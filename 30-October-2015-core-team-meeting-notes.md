Attending: @lukemelia, @achambers, @ghedamat, @duizendnegen

##Features

 * pattern for deploying ember addons with ember-cli (Luke)
  * using ember-cli-deploy to publish ember-cli-deploy and plugins to npm (meta)
  * gh-pages plugin?
  * dummy app
  * relationship to ember-cli-release?
 * fastboot
  * Mattia planning to explore
   * relationship to server?
   * ember-cli should output "CSP lockfile" (Yehuda's idea)
     * Let's open an RFC on ember-cli about this (Aaron) 
 * Add tip to ember-cli-deploy-json-config docs (Mattia)
 * Security (SRI) (Pepijn)
   * invite Jonathan Kingston to Slack
   * Need to set CORS headers on assets for this to work
 * Command to automate one-time configuration (e.g. creating and configuring S3 an bucket) (Aaron)
   * idempotence?
   * wrap ansible or related?
   * community input?
   * new command + hooks
     * can we support user input?
   * Talk to rwjblue
 * ordering of plugins (needing to use the didBuild hook, but also needing the result of revision-key) (Pepijn)
   * ember-cli-deploy-sentry needs to inject a version into 
   * try using before/after package.json
   * note in docs
 * auto-install ember-cli-deploy when user installs a plugin (Mattia)
   * Let's try it on plugin pack first
   * Update docs to reflect only needing to run ember install on the plugin pack
 * Plugins that add commands
   * Could work – no immediate use case 
 * plugins that add hooks
   * No.
 * extract pipeline to npm package (Luke)
   * Add API for adding/removing hooks?
   * Should configuration be included? How about base plugin code?
   * Resolved: let's live with it for a while and learn before we extract.
 * ember-cli-deploy for non-Ember apps (Pepijn)
   * Talk to James Craft / Immanuel
   * Goal: blog post on how to do this
 * a deploy server that has chat integration so you can deploy from Slack, via web ui, etc (hubot?) (@ghedamat/@chrislopresto)
   * We don't want to encourage people to deploy from their desktop
   * Hubot approach
   * Blog post
 * Capture and display more revision data? (Aaron)
   * display-revisions plugin already supports outputting author and timestamp
 * Context is fragile and could cause problems with change (Pepijn)
   * Make output for config functions more descriptive
   * Architectural vision for this
 * Version dependencies between ember-cli-deploy and plugins/plugin-packs (Luke)
   * Plugin could declare ember-cli-deploy version dependency in semver
   * Could we use peerDepedencies for this?
   * Pass plugins the ember-cli-deploy version in createDeployPlugin call and base plugin can validate based on local semver 
 * What are the things that bug us about ember-cli-deploy right now?
  * context potentially brittle
  * no support for per hook plugin order
  * version dependencies
  * docs can be better
 * ember deploy should have a configurable default deployTarget but not a default one (Aaron/Pepijn)
 * Fingerprinting as an addon (possible alternative to broccoli-asset-rev?) (Aaron)
   * rwjblue had a recommendation for how to do this
 * Refactor to use tasks consistently (Mattia)
 * Dry run option?

## Teaching/Adoption

 * quick start for creating a new plugin, including a starter kit (Aaron/Mattia)
  * Get input from Jonathan
  * Make this very stripped down and include tests
 * Thinking through some sort of service/website/command line tool that guides people through the process of thinking through what parts they want to make up their pipeline  (deploy to s3, redis, gzip etc) and then outputs what they need to install to do this....Or maybe generates a plugin pack for them on the fly that includes the latest plugins. (Pepijn)
 * Screencast of getting people onto ember-cli-deploy
  * Solicit volunteers (Luke)
  * All core team members to do at last one
 * Pipeline visualization tool? (Luke)
   * Alex Speller might want to help
 * Need to get 0.4 plugins flagged prominently as 0.4-compatible (Mattia)
 * Somehow extend emberaddons.com and/or emberobserver.com to highlight ember-cli-deploy plugins?
   * New dedicated plugins listing section of emberaddons.com?

## Project Leadership
 * shared values & vision:
  * learning Ember stuff
  * contributing on a place we're comfortable with
  * potentially offering ECD as a service, first seeing how people use 0.5
 * Roadmap:
  * Blockers to 1.0 are a plan for dealing with version dependencies & context / plugin communication stability
  * dev speed is slow-ish given time availability, but this is just fine since we're trying to learn how people go about solving deployment with 0.5
  * goal for now: get migration and adoption, and learn
  * Docs should emphasize Slack & us wanting to help (Mattia)
 * welcoming contributors:
  * point people from Slack to open issues
  * create issues on individual plugins
 * Threats:
  * Fastboot, but most likely will just add more stuff in our domain (managing normalized servers)
  * apps breaking unexpectedly - Mattia will go and write some smoke tests based on lightning & rails
 * Misc.
  * integrate EmberCamp presentation/video into docs, when available (Mattia)
  * README to link directly to docs, be less empty and have sort of a starter run-through (Aaron)
  * mention consultancy solutions somewhere on the site (Luke)
  * getting some design help would be great (Luke)

![F2F](https://pbs.twimg.com/media/CSkCHC4UcAEpWYN.jpg)