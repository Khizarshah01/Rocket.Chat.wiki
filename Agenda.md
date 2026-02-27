This is my personal understanding of how Agenda works in `Rocket.Chat`. It might be wrong in places or oversimplified. so do not treat this as official docs. The best way to truly understand is always to read the codebase and official docs yourself. 

**This is just me exploring and writing like a real open sourcer do :)**


***

### What is Agenda and why Rocket.Chat uses it
Agenda is a lightweight, MongoDB-backed job scheduling library for Node.js, designed to manage, queue, and process background tasks It allows developers to define, persist, and run recurring or one-time tasks (like email notifications or data processing) with support for concurrency, priority, and human-readable syntax (e.g., "every 5 minutes"). 

Now understand inside rocketChat, rocetchat do not use Agenda directly from npm. They maintain their own forked version of it, which means they took the original library and customized it to fit their specific needs.

After seeing the `packages/agenda/package.json`, there is cleary mention `"description": "Fork of https://github.com/agenda/agenda"` so I'm sure it is forked.
> Idk why they decided to fork it instead of using the original, maybe to have more control over the scheduling behaviour ;)
