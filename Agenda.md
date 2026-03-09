This is my personal understanding of how Agenda works in `Rocket.Chat`. It might be wrong in places or oversimplified. so do not treat this as official docs. The best way to truly understand is always to read the codebase and official docs yourself. 

> This is just me exploring and writing like a real open sourcer do :)


***

## What is Agenda and why Rocket.Chat uses it
[Agenda](https://github.com/agenda/agenda) is a lightweight, MongoDB-backed job scheduling library for Node.js, designed to manage, queue, and process background tasks It allows developers to define, persist, and run recurring or one-time tasks (like email notifications or data processing) with support for concurrency, priority, and human-readable syntax (e.g., "every 5 minutes"). use this to deep dive more [Blog](https://abhiarrathore.medium.com/node-js-agenda-internal-working-deep-dive-8e96a206fa62)

Now understand inside rocketChat, rocetchat do not use Agenda directly from npm. They maintain their own forked version of it, which means they took the original library and customized it to fit their specific needs.

After seeing the `packages/agenda/package.json`, there is cleary mention `"description": "Fork of https://github.com/agenda/agenda"` so I'm sure it is forked.
> Idk why they decided to fork it instead of using the original, maybe to have more control over the scheduling behaviour ;)


***

##  The Three Layers
So after reading some file and using some ai tools i found out agenda have 3 layers in rocketChat
* The engine `packages/agenda`
* A wrapper `packages cron`
* The Actual Jobs `app/meteor/server/cron`

but before going into each layer, let me explain why Agenda even exists here.
you might think. nodejs already has `setInterval`, why not just use that? I thought the same thing. The problem is `setInterval` lives in memory. If the server restarts, your job is gone forever. And if rocketChat is running on 3 servers simultaneously, the same job runs 3 times at the same time : conflict ;)

so think of Agenda like a global `setInterval`: instead of living in one nodejs process, it lives in `MongoDB`. So it survives restarts, works across multiple servers without conflicts, and keeps a history of everything that ran.

**Layer 1:  The Engine** `packages/agenda`

this is the forked Agenda library itself. the raw core where everything actually happens, job definitions, scheduling logic, polling MongoDB every, and executing jobs on time. 

**Layer 2:  The Wrapper** `packages/cron`

Rocket.Chat built this themselves on top of the engine. I think the main purpose is to make Agenda easier to use inside Rocket.Chat. Instead of every feature dealing with raw Agenda complexity, they just use this wrapper. It also automatically records history every time a job runs or fails.

**Layer 3: The Actual Jobs** `apps/meteor/server/cron`

This is the part closest to the actual features of rocketChat. These are just files that register their background tasks. they don't care about MongoDB, locking, or how Agenda works internally. They just say, "hey run this task every hour" and pass it to the wrapper. that's it, their job is done.
things like cleaning up file uploads, processing video conferences, all of them live here, and just register themselves.


a good way to think about it:

```
Layer 1 = the kitchen (does the actual cooking)
Layer 2 = the waiter (takes orders and brings food)
Layer 3 = the customers (just place their order and wait)
```

## How Data is Stored: The Dual Collections

While exploring the database models, i found that the scheduling system splits its data across two distinct MongoDB collections, linked together by the job `name`.

1. rocketchat_cron : This collection is managed natively by the Agenda engine. It acts as the source of truth for what a job is and when it should run next.
 - Key fields: `name`, `nextRunAt`, `repeatInterval`, and `lockedAt`.
 - The Locking Mechanism: To solve the multi-server concurrency issue, Agenda uses the `lockedAt` field. When a server picks up a job, it atomically sets `lockedAt`. Other servers see this lock and ignore the job until it finishes.

2. rocketchat_cron_history : This collection is managed entirely by Rocket.Chat custom Layer 2 Wrapper (packages/cron). Agenda itself doesn't keep a permanent history of every execution, so Rocket.Chat built this collection to maintain an audit trail.

- Key fields: `name`, `intendedAt`, `startedAt`, `finishedAt`, and `error`.
- Status is Derived, Not Stored: Interestingly, there is no single status: "failed" field in the database. A job status has to be deduced logically from the timestamps:

      > If error exists = Failed
      > If finishedAt exists = Success
      > If neither exist but the record is there = Running

# I will add more details once I go more deep dive :)