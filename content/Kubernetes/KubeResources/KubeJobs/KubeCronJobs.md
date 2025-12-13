CronJob

1. Define a cronjob
	1. kubectl apply -f cronjob.yaml
2. CronjobController
	1. Watches CronJobs; on schedule - > creates a job
3. Kubernetes API Objects
	1. Schedule "* * * * *"
4. Job (API object)
	1. Represents a one time execution
5. Spawns pod
6. Job completion (records history)


CronJob -> Job -> Pod