
Completions
- Specifies the desired number of successfully finished pods the job should run with.
- Setting to null means that the success of any pods signals the success of all pods, allows parallelism to have any positive value
- Setting to 1 means that parallelism is limited to 1 and the success of that pod signals the success of the job

manualSelector
- manualSelector controls generation of pod labels and pod selectors. Leave 'manualSelector' unset unless you are certain what you are doing. When false or unset, system pick labels unique to this jo and appends those labels to the pod template. hen true, the user is responsible for picking unique labels and specifying the selector. Failure to pick a unique label may cause this and other jobs to not function correctly

parallelism
- Specifies the maximum desired number of pods the job should run at any given time. The actual number of pods running in steady state will be less than this number when 
	- ((.spec.completions - .status.successful) <.spec.parallelism), i.e.e when the work left to do is less than max parallelism.