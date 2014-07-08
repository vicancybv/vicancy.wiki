Vicancy Git & CI workflow
=========================

Repository layout
-----------------

Two main branches:
* **master** - staging branch, all working code goes here
* **production** - production branch, working code from staging branch goes here 

Why **master** branch for staging?
* It is common for people to commit to master
* Many software checkouts and commits to master by default
* So there's no problem when people will commit to master, even accidentally

Server infrastructure
---------------------

* **Production** instance (vicancy.herokuapp.com, vicancy.com)
  * Client-facing instance, mission-critical
  * Gets code from production brach
  * **Why this instance?** Used by clients
* **Staging** instance (vicancy-staging.herokuapp.com)
  * Used internally
  * Gets code from master branch
  * Database gets duplicated from production database on each update
  * **Why this instance?** Run code updates on environment identical to production, catch bugs before they show up in production 
* **Sandbox** instance (vicancy-sandbox.herokuapp.com)
  * Used internally
  * Gets code from master branch
  * **Why this instance?** Play with new code where data is persisted across updates, keep special-case/test data here which happens rarely in production/staging instances 

Continuous integration & deployment
-----------------------------------

**Staging** branch:
* After commit to master branch, CI service will build it and deploy to staging & sandbox heroku servers

**Production** branch:
* After commit to production branch, CI service will build it and deploy to production heroku server


Workflow
--------

* Work in feature branches (either local or remote)
* Once the feature is complete, commit it into master branch
* Play with it on sandbox and/or staging servers
* Once considered ok, push staging branch into production: `git push origin master:production`

