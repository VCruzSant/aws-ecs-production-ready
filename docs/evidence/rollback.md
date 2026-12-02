# Circuit breaker rollback

A broken image was deployed to a running `dev` environment on 2026-12-02 (UTC times). Revision 9 runs the good image, tag `54d769b`. Revision 10 runs an image that exits with code 1 at start, built locally from the good one and never committed. One task was desired. Account ID, resource IDs and the load balancer name are removed.

## Steps

```bash
printf 'FROM %s\nCMD ["sh","-c","echo starting broken build; exit 1"]\n' "$GOOD_IMAGE" | docker build --platform linux/amd64 --provenance=false -t "$REPO:broken-rollback-test" -
docker push "$REPO:broken-rollback-test"
aws ecs register-task-definition --cli-input-json file://broken.json
aws ecs update-service --cluster "$CLUSTER" --service "$SERVICE" --task-definition "$BROKEN_REVISION"
```

`broken.json` is the current task definition with only the image changed. The update was sent by hand, not by the deploy workflow.

## Timeline

`aws ecs describe-services`, the deployments of the service:

```
22:02:31  PRIMARY IN_PROGRESS failed=0 running=0 revision 10 | ACTIVE COMPLETED running=1 revision 9
22:04:04  PRIMARY IN_PROGRESS failed=1 running=0 revision 10 | ACTIVE COMPLETED running=1 revision 9
22:05:55  PRIMARY IN_PROGRESS failed=2 running=0 revision 10 | ACTIVE COMPLETED running=1 revision 9
22:07:18  PRIMARY IN_PROGRESS failed=3 running=0 revision 10 | ACTIVE COMPLETED running=1 revision 9
22:07:36  PRIMARY IN_PROGRESS running=1 revision 9           | ACTIVE FAILED failed=3 revision 10
22:08:59  PRIMARY COMPLETED running=1 revision 9
```

Service events, trimmed to the failure and the rollback:

```
22:02:37  has started 1 tasks
22:03:56  has started 1 tasks
22:05:50  has started 1 tasks
22:07:09  has started 1 tasks
22:07:31  (deployment <revision 10>) deployment failed: tasks failed to start.
22:07:31  rolling back to deployment <revision 9>.
22:08:51  (deployment <revision 9>) deployment completed.
22:08:51  has reached a steady state.
```

Three tasks of revision 10 stopped with `EssentialContainerExited` and exit code 1. A fourth also exited with code 1, and the rollback stopped it. The rollback began 5 minutes after `update-service` and the service was steady 6 minutes 23 seconds after it.

## Availability

One request to `/health` through the load balancer, about every 1.3 seconds, from 10 seconds before the update until after the service was steady:

```
22:02:18 200 {"status":"ok","version":"54d769b"}
22:09:16 200 {"status":"ok","version":"54d769b"}

319 requests, 319 answered 200 with version 54d769b
```

No response was lost in this run. The task of revision 9 kept running while revision 10 failed.

## After

`make tf-plan` right after the rollback: `No changes. Your infrastructure matches the configuration.` The broken revision was deregistered and sent for deletion, then `make tf-destroy` removed the environment: `Destroy complete! Resources: 67 destroyed.` A check of the region afterwards found no cluster, load balancer, NAT Gateway, database, secret, repository, log group, alarm or topic. ECS keeps inactive task definition revisions, at no cost.
