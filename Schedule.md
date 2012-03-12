##Ovewview
对于固定时间间隔的任务，JDK自带的Executor已足够好。

简单的Cron式定时任务，Spring自带的Scheduler也能执行，不再一定需要quartz了。
Spring的Scheduler模块还有[schedule-task的namespace](http://static.springsource.org/spring/docs/3.1.x/spring-framework-reference/html/scheduling.html#scheduling-task-namespace-scheduled-tasks)，可以快速配置任务执行，但我觉得它在JVM退出时只有简单的shutdown()或shutdownNow（），控制不够细腻，还是自己来控制好了，见showcase中的JdkTimerJob.java 和 SpringCronJob.java。  
至于Spring的annotation式配置任务，感觉是严重的白费力了，配置总是要摆在xml里的。

Quartz更大的优势体现在保证集群中有且仅有一台服务器执行了任务。

##Quart2.1与Spring3.1+
Quartz2.1的API已经不再使用Spring的封装了。如果继续用，在applicationContext-*.xml中的JobDetailBean改为JobDetailFactoryBean，MethodInvokingJobDetailBean改为MethodInvokingJobDetailFactoryBean  
SimpleTriggerBean改为SimpleTriggerFactoryBean， CronTriggerBean改为CronTriggerFactoryBean

最后升级一下数据库(如果有集群的，用jdbc持久化的话)
