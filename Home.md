# Welcome to the confinale-loggr wiki!

## Requirements engineering (15min)

## Domain (30min)

## UC1: CRUD Worklogs (1h)

## UC2: Multi-user worklog administration (30min)

## UC3: Approval of worklogs (30min)

## UC4: Statistics (1h)

## Learnings / Notes
Using jHipster saves a lot of work, but as always when everything has its downsides. By creating a whole bunch of classes, lots of control gets lost. The developer has to find the proper file in the jungle of created files. I usually prefer to have the overview of the architecture, rather than having a automagically working system.

Re-generating models causes lots conflicts in views, the cli `yo jhipster:*` cannot handle conlict merging, one can chose only mines or theirs or postpone. This leads to lot of work to be re-done (without forgetting which files you've changed).

Working with the `User (JHI_USER)` entity is limited. For example there is no ability of doing ManyToMany to this entity.

## Todo / Open
### Statistic
Statistics are done currently by retrieving all `WorkLog` entities with `findAll()` on the repository. The result is aggregated to Project => Total Worked Hours within the java business logic. This could be done faster with a better query. Since this is a prototype, this was not a requirement.

### E2E tests
E2E tests for statistics would be great as well. Maybe I'll do this after the 4 hours of reserved time for the project just to make things complete.