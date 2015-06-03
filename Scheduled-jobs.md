From DE 1.3, you can easily transform a Spring bean into a Quartz cron job (https://wiki.alfresco.com/wiki/Scheduled_Actions)

Annotate your class with `ScheduledQuartzJob` and implement the `org.quartz.Job` interface.

```java
@Component
@ScheduledQuartzJob(name = "test", cron = "0/15 * * * * ?", group = "demo")
public class ScheduledDummyJob implements Job {
	public void execute(JobExecutionContext jobExecutionContext) throws JobExecutionException {
		// do something every 15 seconds
	}
}
```

These jobs can be managed using JMX, just like any other Alfresco scheduled job/action.

_note that quartz jobs are different from the standard Spring `@Scheduled`jobs which cannot be managed via JMX and support a more limited cron scheme._ 