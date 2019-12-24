# [Twelve Factor App](https://12factor.net)

- A methodology for building software-as-a-service app that:
  - Use declarative formats for setup automation
    - Minimises time and cost for new developers joining the project
  - Have a clean contract with the underlying operating system
    - For maximum portability between execution environments
  - Are suitable for deployment on modern cloud platforms
    - Removing the need for servers and systems administration
  - Minimise divergence between development and production
    - Enabling continuous deployment for max agility
  - Can scale up without significant changed to tooling, architecture or dev practises

## i. Codebase

- Always tracked in version control
- One-to-one correlation between the codebase and the app
  - Multiple codebases != an app = a distribution system
  - Each individual component is an app
  - Multiple apps sharing the same code is a violation of TFA
  - Factor shared code into libraries which can be included in a dependency manager
- Many deploys (a running instance of the app) -> production and one or more staging sites
- Codebase is the same across all deploys, although different versions may be active in each deploy

## ii. Dependencies

- Packaging systems used for distributing support libraries (e.g. Rubygems for Ruby)
- Libraries installed through a packaging system can be installed system-wide (aka site packages)
- Vendoring or Bundling: Libraries scoped into the directory containing the app
- **TFA never relies on implicit existence of system-wide packages**
  - All dependencies are declared via a dependency declaration manifest
    - Simplifies setup for new developers to the app (e.g. `bundle install`)
  - Uses a dependency isolation tool to ensure no implicit dependencies leak in from the surrounding system
  - Applied for both dev and prod
  - E.g. In Ruby, `Gemfile` manifest for dependency declaration and `bundle  exec` for dependency isolation
- **TFA do not rely on implicit existance of any system tools**
  - E.g. `curl` may exist on most systems but there is no guarantee it will exist on all systems
  - If the app needs to shell out to a system tool, that tool should be vendored into the app

## iii. Config

- Everything that is likely to vary between deploys
  - Resource handles to the database
  - Credentials to external services (E.g. AWS S3)
  - Per-deploy values such as the canonical hostname for the deploys
- Storing configs as constants in code = violation of TFA
- **TFA requires strict separation of config from code**
  - Config varies between deploys, code does not
- Test: can the codebase be open source at any moment 
- NB: This does not include internal app config such as `config/routes.rb`
- Use config files that are not checked into version control
  - It is easy to mistakingly check in a config file to the repo
  - Config files may be stored differently making it hard to maintain
- Use environment variables
  - Easy to change between deploys without having to change code
  - Little chance they will be checked into the repo accidentally
  - Language/OS-agnostic
- Use grouping of environments named after specific deploys (E.g. development, test, prod)
  - This method does not scale cleanly
  - The more deploys created the more names are necessary, managing this becomes difficult

## iv. Backing Services

- Any service the app consumes (E.g. datastores like MySQL)
  - Treat them as attached resources
- **TFA makes no distinction between local and third party services**
  - Attached resources are accessed via a URL or other credentials stored in config
  - Should be able to swap out local and third party without any changes to the apps code
- Each backing service is a resource
  - E.g. databased are attached resources, this indicates their loose coupling to the deploy they are attached to
  - Attached resources should be able to be attached and detached from deploys

## v. Build, Release, Run

- Build and run stages should be strictly seperate
  - It is impossible to make changes to the code at runtime since there is no way to make changes back to the build stage
- Transforming codebase into a non-dev deploy
  1. **Build**: converts a code repo into an executable bundle. Using a version of the code at a specified commit by the deployment process. The build fetches dependencies and compiles binaries and assets
  2. **Release**: takes the build and combines it with the deploys current config. Ready for execution in the execution environment
  3. **Run**: aka runtime. Runs the app in the execution environment
- Rollback tools are used to easily manage reverting to a previous release
- Each release should have a unique release id and should not be mutated, all changes should be a new release
- Build stage should be complex and triggered by a developer
- Run stage should have few moving parts

## vi. Processes

- Execute the app as one or more stateless processes
- **TFA processes are stateless and share-nothing**
  - Any data must be stored in a stateful backing service (database)
- Never assume that anything cached in memory or on disk will be available
- Sticky sessions (violation of TFA): caching user session data in memory of the apps process and expecting future requests from the same visitor to be routed to the same process
  - Load balancer has to hold onto information
  - Sticky sessions don't work for scaling out

## vii. Port Binding

- **TFA is completely self contained**
  - No reliance on runtime injection
  - It exports HTTP as a service by binging to a port and listening to requests coming to that port
- Use dependency declaration to add a webserver library to the app
- Port binding means one app can become the backing service for another app

## viii. Concurrency

- Scale out via the Process Model
- Process model: dividing workload and scaling up. Running program = process
- Architecture of the app can handle diverse workloads by assigning each type of work to a process type
  - E.g. HTTP request can be handled by a web process, while a long-running background task handled by a worker process
  - Does not exclude individual processes from handling their own internal multiplexing via threads inside the runtime VM
- Following the share-nothing and horizontal partitionable nature of a TFA, means adding concurrency should be simple and reliable
- Process formation: array of process types and number of processes of each type
- Should rely on the OS process manager to manage output streams, respond to crashed processes and handle user-initiated restarts and shutdowns
- Finding the bottle neck when scaling up > finding that bottle neck means that the scaling up has not beein implemented properly

## iv. Disposability

- Processes should be disposable - can be started or stopped at a moment's notice
- Facilitates
  - Fast elastic scaling
  - Rapid deployment of code/config changes
  - Robustness of prod deploys
- Strive to minimise start up time
  - Allows for agility in the release process/scaling up
  - Aids robustness (process manager can more easily move processes to new physical machines)
- Graceful shutdown when a SIGTERM (termination request) is received from the process manager
  - Web process shutdown
    - Ceasing to listen to the service port (refusing any new request)
    - Allow current requests to finish
    - HTTP requests are short (no more than a few seconds)
      - For long polling, client should be able to attempt to reconnect when the connection is lost
  - Worker process shutdown
    - Returning to the current job to the work queue
- Robust against sudden death (failure in the underlying hardware)
  - Use a robust queueing backend
- **Handle unexpected, non-graceful terminations**

## x. Dev/Prod Parity

- **Keep dev, staging and prod as similar as possible**
- Gaps between dev and prod
  1. Time gap
      - working on code for days, weeks, months to go to prod
  2. Personnel gap
      - devs write code, ops engineers deploy it
  3. Tools gap
      - tools vary from dev to prod
- **TFA is designed for continuous deployment** keeping the gap between dev and prod small
- Making the gap smaller
  1. Deploy code within hours or minutes
  2. Devs closely involved in deploying 
  3. Keep dev and prod as similar as possible
- **Backing services such as DB's is where parity is important**
  - Can use lightweight for local and more robust for production (E.g. SQLite and PostgreSQL)
  - Could mean tiny incompatibilities appear, meaning tests in dev and staging pass and fail in prod
  - Creates friction in continuous deployment

## xi. Logs

- Visibility into the behaviour of the running app
- Stream of events collected from the output streams of all running processes and backing services
  - Flow continuously as long as the app is running
- **TFA never concerns itself with routing or storage of its output stream**
- Allows for
  1. Finding specific events in the past
  2. Large scale graphing of trends (E.g. requests per minute)
  3. Active alerting
- Don't confuse logs with metrics
- Have meaningful logs

## xii. Admin Processes

- Run admin/management tasks as a one-off process
  - DB migrations
  - Running console
  - Running one-time scripts
- Should be run in an identical environment and run against a release