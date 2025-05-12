# Overview

Data import jobs are defined as CLI commands in the NestJS backend.

A separate entrypoint to the Nest app is defined in `/src/cli.ts`, and can be run by specifying it in the start command.

`nest start --entryFile=./src/cli.js`

Specific commands and arguments can then be specified:

`nest start --entryFile=./src/cli.js -- import -j parks`

Commands are defined in `app.commands.ts` using the nest-commander library. [Docs are available here.](https://docs.nestjs.com/recipes/nest-commander)

## Job Scheduling

Jobs are scheduled and executed using OpenShift's native CronJob definitions, defined in import-jobs.yaml in the backend templates:

![image](https://github.com/user-attachments/assets/55e18f70-b31b-49b0-a9ed-b1a68e785984)

## Parks Import

### Running Locally

Ensure the `BC_PARKS_API_URL` and `BC_PARKS_API_KEY` environment variables are set, then run the command below while the database is running and accessible:

`nest start --entryFile=./src/cli.js -- import -j parks`

A script for this is also defined in `package.json`, so you can run:

`npm run import:parks`

### Running on Dev

There is a flag that determines if the import job runs for the dev environments, which is set to false by default. To run the job for your environment, set the global -> `importEnabled` flag to true in the values file for the desired environment:

![image](https://github.com/user-attachments/assets/9623a974-c752-47e0-89dd-93384b32ef0f)

Once this change is merged to main, the job is on a two hour schedule, so you will need to wait or manually create the job:

![image](https://github.com/user-attachments/assets/4ac5283b-2625-418a-a025-337613739a7c)

Make sure to revert this change after.



