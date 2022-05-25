# 🐛 Errors

<details>

```terminal
Todoser [master●●] % rails s                                   
Warning: the running version of Bundler (2.1.2) is older than the version that created the lockfile (2.3.4). We suggest you to upgrade to the version that created the lockfile by running `gem install bundler:2.3.4`.
=> Booting Puma
=> Rails 6.1.4.6 application starting in development 
=> Run `bin/rails server --help` for more startup options
Puma starting in single mode...
* Puma version: 5.6.2 (ruby 2.7.0-p0) ("Birdie's Version")
*  Min threads: 5
*  Max threads: 5
*  Environment: development
*          PID: 34826
* Listening on http://127.0.0.1:3000
* Listening on http://[::1]:3000
Use Ctrl-C to stop
Started GET "/" for 127.0.0.1 at 2022-05-25 12:19:02 +0300
   (0.3ms)  SELECT sqlite_version(*)
   (0.2ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
Processing by WelcomeController#index as HTML
  Rendering layout layouts/application.html.slim
  Rendering welcome/index.html.slim within layouts/application
  Rendered welcome/index.html.slim within layouts/application (Duration: 19.6ms | Allocations: 9408)
[Webpacker] Compiling...
[Webpacker] Compilation failed:
Internal Error: todoser@workspace:.: This package doesn't seem to be present in your lockfile; run "yarn install" to update the lockfile
    at tF.getCandidates (/Users/vovs03/.yarn/releases/yarn-3.2.0.cjs:437:4480)
    at wd.getCandidates (/Users/vovs03/.yarn/releases/yarn-3.2.0.cjs:395:1281)
    at /Users/vovs03/.yarn/releases/yarn-3.2.0.cjs:441:7765
    at Pg (/Users/vovs03/.yarn/releases/yarn-3.2.0.cjs:394:11098)
    at le (/Users/vovs03/.yarn/releases/yarn-3.2.0.cjs:441:7745)

  Rendered layout layouts/application.html.slim (Duration: 2521.4ms | Allocations: 36260)
Completed 500 Internal Server Error in 2574ms (ActiveRecord: 0.0ms | Allocations: 50419)



Webpacker::Manifest::MissingEntryError - Webpacker can't find application.js in /Users/vovs03/code/Todoser/public/packs/manifest.json. Possible causes:
1. You want to set webpacker.yml value of compile to true for your environment
   unless you are using the `webpack -w` or the webpack-dev-server.
2. webpack has not yet re-run to reflect updates.
3. You have misconfigured Webpacker's config/webpacker.yml file.
4. Your webpack configuration is not creating a manifest.
Your manifest contains:
{
}:
  app/views/layouts/application.html.slim:10

Started POST "/__better_errors/c534343896ebbc0a/variables" for 127.0.0.1 at 2022-05-25 12:19:05 +0300
Since there is no EDITOR or BETTER_ERRORS_EDITOR environment variable, using Textmate by default.
^C- Gracefully stopping, waiting for requests to finish
=== puma shutdown: 2022-05-25 12:26:18 +0300 ===
- Goodbye!
Exiting
```

</details>

> Note: You must restart `bin/webpack-dev-server` for changes to take effect