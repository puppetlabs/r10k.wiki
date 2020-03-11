# 2020-03-11

## Priorities discussion

In no specific order...

* Dependency resolution
  * First pass: lockfile generation
  * Second pass: automatic resolution on installation
  * See also: reidmv may have some work in this space, we should sync with them.
    * (Let's have a meeting with Reid to chat about this)
    * adrienthebo has discussed generating artifacts for Puppet code, does this intersect?
    * filesync/code manager might touch this
  * Design this feature in another wiki page?
* Windows support?
  * Does puppetserver support Windows? No, but `puppet apply` works on windows
  * How many people need this? How difficult will this be? (Probably high cost)
  * Willing to prioritize this if there's demand, but won't immediately jump this to the front of the queue
* Performance/parallelization
  * Shallow clones (see also: puppetlabs-stdlib)
  * Fast checking for Puppetfile module status - checking if an on-disk module takes 80ms, some PE customers have 1000+ modules. There should be opt-in functionality for skipping this check.
  * Two phase plan/apply update process - check the status of the world, perform git fetches and module updates, and then apply all changes at once
