---
title: Scheduled Tasks
description: Run code on a timetable with schedulers and tasks, from a script or a scheduler class, on one machine or across several.
icon: phosphor-duotone:clock-countdown
---

A scheduler runs tasks on a timetable. MatchBox's scheduler behaves like BoxLang's: the same functions, the same task methods and the same error messages. The tasks run as fibers, so they work the same on every target, including the browser.

```boxlang
s = schedulerNew( "reports" );

s.task( "heartbeat" )
    .call( () => println( "still here" ) )
    .every( 30, "seconds" );

s.task( "nightly" )
    .call( () => println( "building the report" ) )
    .everyDayAt( "02:00" );

s.startup();
sleep( 100000 );
s.shutdown();
```

## Schedulers

| Function | What it does |
| --- | --- |
| `schedulerNew( name [, timezone [, force]] )` | Creates and registers a scheduler. A name that exists is an error unless `force` is true. The time zone defaults to the machine's. |
| `schedulerGet( name )` | The registered scheduler, or an error that lists the registered ones. |
| `schedulerGetAll()`, `schedulerList()` | All schedulers, or their names. |
| `schedulerStats( [name] )` | The statistics of the tasks of one scheduler, or of all. |
| `schedulerShutdown( name )`, `schedulerRestart( name )` | Stop a scheduler, or stop and start it again. |
| `schedulerStart( className [, name [, force]] )` | Builds a scheduler from a [scheduler class](#scheduler-classes) and starts it. |

A scheduler object has `task( name [, group] )`, `startup()`, `shutdown( [force [, timeout]] )`, `restart()`, `hasStarted()`, `isShuttingDown()`, `getSchedulerName()`, `setSchedulerName()`, `getTimezone()`, `setTimezone()`, `getRegisteredTasks()`, `hasTask()`, `removeTask()`, `clearTasks()` and `getTaskStats()`.

## Tasks

`task()` returns a task that you describe with a chain of calls, then start with the scheduler.

- **What to run:** `call( function )`, or `call( object )` to run its `run()` method, or `call( object, "method" )`.
- **How often:** `every( amount, unit )`, `everySecond()` and the other `every` helpers, `delay( amount, unit )` for the first run, `spacedDelay( amount, unit )` for a pause counted from the end of each run, and `cron( expression )` with 5, 6 or 7 fields, names, steps and `L`.
- **At a time:** `everyHourAt()`, `everyDayAt( "HH:mm" )`, `everyWeekOn()`, `everyMonthOn()`, `everyYearOn()`, `onWeekdays()`, `onWeekends()`, the weekday helpers and the business day helpers.
- **Within limits:** `startOn()`, `endOn()`, `startOnTime()`, `endOnTime()`, `between( start, end )` and `when( function )`, which decides each tick.
- **Around a run:** `before()`, `after()`, `onSuccess()` and `onFailure()`. `after` and `onSuccess` get the result as an `Attempt`.
- **Flags:** `withNoOverlaps()`, `onOneServer()`, `setMeta()` and the getters (`getStats()`, `getLastResult()` and the rest).
- **By hand:** `task.run()` runs the task now, checks included. `task.run( true )` skips the checks.

A task body that calls `sleep()` lets the other tasks run. A body that works without ever yielding holds up the others, because tasks share one thread.

A shutdown closes the scheduler to new work and runs `onShutdown()`. When runs are in progress it finishes in the background, so `hasStarted()` stays true until the runs end or the grace is over. A scheduler that has stopped does not hold the program open: a script ends after `shutdown()` even when its tasks run only every hour.

## Scheduler classes

A class can describe a whole scheduler. MatchBox puts a `scheduler` variable in it and calls `configure()`:

```boxlang
class {
    function configure() {
        scheduler.setSchedulerName( "jobs" );
        scheduler.task( "tick" ).call( () => println( "tick" ) ).every( 5, "seconds" );
    }
    function onStartup()  { println( "started" ); }
    function onShutdown() { println( "stopping" ); }
    function beforeAnyTask( task ) {}
    function afterAnyTask( task, result ) {}
    function onAnyTaskSuccess( task, result ) {}
    function onAnyTaskError( task, error ) {}
}
```

`schedulerStart( "Jobs" )` builds and starts it. The hooks run in BoxLang's order, and `restart()` runs `onShutdown()`, `configure()` and `onStartup()` again.

Run a scheduler class from the command line with `matchbox schedule`:

```bash
matchbox schedule Jobs.bx
```

It prints BoxLang's messages, runs until you press Ctrl+C, and shuts the scheduler down. A file that is not `.bx`, or does not exist, is a one-line error and exit code 1.

## The `bx:schedule` component

`bx:schedule` creates and manages tasks that a scheduler keeps between runs. Tasks go to the scheduler `bxschedule` unless you name another with `scheduler`, and they are saved in the tasks file.

```boxlang
bx:schedule action="create" task="nightly" url="https://example.com/report" cronTime="0 2 * * *";
bx:schedule action="create" task="sync" class="models.Sync" method="run" interval="3600";
bx:schedule action="create" task="ping" url="http://localhost/ping" port="8080" interval="60";
bx:schedule action="list" result="tasks";
bx:schedule action="pause" task="sync";
bx:schedule action="resume" task="sync";
bx:schedule action="run" task="sync";
bx:schedule action="delete" task="nightly";
```

The tag needs exactly one of `url` (an HTTP GET, on `port` when you give one) or `class`. A record in the tasks file with no `url` runs a template instead (the `file` in `path`, or `path` itself) in place with `include`; a record with none of the three is skipped with a warning. `retryCount` is stored only, as in BoxLang: a failed run is not retried.

| Action | What it does |
| --- | --- |
| `create` | Adds a task. It is an error when the task exists. |
| `update`, `modify` | Adds the task, or replaces it. |
| `delete`, `run`, `pause`, `resume` | Work on one task. |
| `list` | Returns the tasks (`name`, `group`, `disabled`, `url`, `class`, `method`, `cronTime`, `retryCount`, `scheduledAt`, `registeredAt`, `error`, `errorMessage`) in `result`, or prints them as JSON. |
| `pauseall`, `resumeall` | Pause or resume every task of the scheduler, or of a `group`. |
| `reload` | Registers the scheduler's tasks again from the tasks file. |

A task needs exactly one of `url` (an HTTP GET) or `class` (an instance whose `method` runs, `run` by default; it can define `before`, `after( result )`, `onSuccess( result )` and `onError( exception )`, and has a `scheduler` variable), and one of `interval` (`once`, `daily`, `weekly`, `monthly`, or seconds of 60 or more), `cronTime` or `isDaily`. The other attributes are `group`, `startDate`, `startTime`, `endDate`, `endTime`, `repeat`, `exclude` (dates to skip), `username` and `password` (basic authentication), `publish`, `path`, `file` and `overwrite` (save the response), `onException` (`refire`, `pause` or `invokeHandler`), `eventHandler`, `onComplete`, `cluster` and `overlap`.

The tasks file is `scheduler.tasksFile`, or `config/tasks.json` in the MatchBox home. Its tasks are registered, with their paused state, the first time you use their scheduler. The credentials of a task (`username`, `password`, `proxyUser`, `proxyPassword`) are written as `bxsecret:` followed by the encrypted value, and read back decrypted. The key is `security.secretSeed` in `boxlang.json` (`security.secretAlgorithm` is `AES` unless you set it). Without one, MatchBox creates a key in `config/.seed` of the MatchBox home the first time it needs it, readable by its owner only. For the same seed the encrypted values are the ones BoxLang writes, so a tasks file and its seed can be moved between the two. Keep the seed out of version control, and back it up with the tasks file: without it the credentials cannot be read.

## Starting with the runtime

When MatchBox starts, the scheduler service registers the scheduler classes listed in `scheduler.schedulers` (the files may hold a nameless class; its `configure()` runs and may rename the scheduler), registers the tasks of the tasks file, and starts every registered scheduler, before your program runs (after any modules are loaded, so a task can use a module's classes). A missing or empty tasks file and no `schedulers` mean nothing starts, and a task you add later with `bx:schedule`, or a tasks file that appears later (see below), still works. When your program ends, the schedulers that were started at startup are shut down (`scheduler.shutdownGraceSeconds` applies), so `matchbox script.bxs` ends as it does in BoxLang. A task whose class or file cannot be found is skipped with a warning in the `scheduler` log.

This works for `matchbox script.bxs`, `--module` programs, `matchbox schedule`, **native binaries** and the **web server**. A native binary carries the scheduler's code, so a `tasks.json` that is added after the binary was built is picked up, and it reads the same layered `boxlang.json`. The server runs the scheduler in its own VM and thread, starts it with the server, and stops it on Ctrl+C or SIGTERM. WebAssembly has no scheduler.

### The scheduler log

The scheduler service writes what it does to `scheduler.log` in the MatchBox logs folder, with BoxLang's wording: `+ Starting up Scheduler Service...`, `+ Loading persisted schedule tasks from [...]`, `+ Registered scheduler [x]`, `  + Loaded persisted task [t]`, `+ Scheduler [x] started in [n]ms`, `+ Scheduler Service started in [n] ms`, `+ Shutting down scheduler [x]`, `+ Scheduler Service shutdown`, and lines for reloads and the file watcher. A new MatchBox home has a `scheduler` logger at `INFO` in `config/boxlang.json`; a home that was created earlier has none until you add one under `logging.loggers`, so it logs warnings and errors only.

### Reloading when the tasks file changes

With `scheduler.reloadOnChange` set to `true` (it is `false` by default), MatchBox watches the folder of the tasks file. When the file is created or changed by something other than MatchBox itself, and stays quiet for half a second, the schedulers it names are reloaded: each is shut down and its tasks are registered again from the file. Changes that `bx:schedule` makes are ignored for 5 seconds. If the file cannot be read, the tasks in memory stay and an error is written to the `scheduler` log.

## The report

`matchbox schedule` without a file prints how scheduling is configured and the tasks in the tasks file. `matchbox schedule --json` prints the same as JSON, and `matchbox schedule --help` shows the usage. Passwords never appear in either. `--bx-home` and `--bx-config` choose the MatchBox home and layer a config file, as for any MatchBox command.

The report reads the configuration and the tasks file, and does not start the scheduler, so its "Loaded schedulers" section always says none are loaded: a scheduler that runs in another process is not visible from it.

## Running on several machines

With a cache that every machine can see, a task that you mark `onOneServer()` runs on one machine per occurrence. Turn clustering on in `boxlang.json`:

```json
{
  "cluster": {
    "enabled": true,
    "cacheName": "bxcluster",
    "heartbeatSeconds": 5
  },
  "scheduler": { "clusterTasks": false, "taskOverlapPolicy": "skip" }
}
```

Declare the cache the machines share under `caches` in the same file, for example a `FileSystemStore` on a shared volume or a [`JDBCStore`](caching.md#keeping-a-cache-in-a-database):

```json
"caches": {
  "bxcluster": {
    "provider": "BoxCacheProvider",
    "properties": { "objectStore": "FileSystemStore", "directory": "/shared/cluster" }
  }
}
```

The settings are read from the layered configuration: the MatchBox home, then `./boxlang.json`, then `--bx-config`. `startup()` checks the cache and fails with a message that says what is wrong when the cache does not exist, cannot be used, or does not return what was written.

- Each occurrence has one record in the cache. A machine waits a random moment, writes a claim, and reads it back twice before it believes it owns the occurrence.
- The owner rewrites the record every `heartbeatSeconds` while the task runs, then records the outcome.
- **An occurrence is never run twice.** If its machine dies, the record stays in flight and no other machine runs it again.
- Each node writes a record (`nodeId`, `hostname`, `ip`, `startedAt`, `heartbeatAt`, and the task load) and each occurrence has a record that names the node that ran it (`nodeId`, `hostname`, `ip`, `status`, `claimedAt`, `finishedAt`). The hostname is the machine's name and the IP is the address that name resolves to, as in BoxLang.
- `scheduler.clusterMode` is `eager` (the default: every node waits a random moment) or `balanced`: nodes publish their record and the task seconds they worked in the last minute, and the busier a node is, the longer it waits (up to 5 seconds) before it claims. The shortest period of a clustered task is 4 seconds in eager mode and 8 in balanced mode.
- With `overlap` set to `skip` (the default), an occurrence is dropped while the previous one still runs on any machine.
- `clusterTasks: true` makes every task clustered on a clustered node. A task that sets `onOneServer()` or `setCluster( false )` always wins.
- `startup()` refuses a task marked clustered on a node that is not clustered, and a clustered task that runs more often than every 4 seconds, with BoxLang's messages.
- If the cache fails after the scheduler started, MatchBox skips that occurrence and prints the error on stderr.


### Starting a cluster node

With `cluster.enabled`, MatchBox checks the coordination cache when it starts, before your program runs: the cache has to exist and give back what is written to it. It has to be declared under `caches` in `boxlang.json`; a program that creates it later is too late, and MatchBox stops with `The cluster coordination cache [name] does not exist...`. From then on the machine is a node of the cluster until the program ends: its record is published every `heartbeatSeconds`, whether or not a clustered task runs, and withdrawn when the program ends.

## What is different from BoxLang

- **One thread.** Tasks are fibers, not threads. They take turns whenever a body sleeps or waits.
- **Interruption only where a run waits.** `shutdown()` waits `scheduler.shutdownGraceSeconds` for runs in progress, then interrupts them: a run that is in a `sleep` wakes up and raises `sleep interrupted`, so its `catch` and `finally` run and it is recorded as failed. `shutdown( true )` interrupts at once. The scheduler then waits `shutdownInterruptGraceSeconds` and warns as BoxLang does. A body that never waits is not stopped, and neither is a wait on a future, a run you started with `task.run()`, or a `sleep` inside a template a persisted task runs with `include`.
- **Server requests.** On the web server the scheduler runs in a VM of its own, so its tasks see the cache, datasources and files, not an application's variables. A `bx:schedule` call made while serving a request goes to that scheduler, so every request sees the same tasks; the answer comes back as JSON, so a `list` result has its dates as text. The scheduler functions (`schedulerGet`, `schedulerNew`) used in a request still act on that request's own VM. The report does not list loaded schedulers.
- **Proxy.** The proxy settings of a task are kept but not applied (`http()` has no proxy option).
- **Clustering** does not report the runs of nodes that vanished.
- **Time zones.** The default zone is the machine's. IANA names need the `timezones` feature, which the browser build includes and ESP32 builds leave out.
- **Cron** is a port of BoxLang's parser, so its messages and its fire times match.
