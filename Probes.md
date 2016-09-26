Probes are small components that verify health, status or any indication that is important to be monitored. This probes may query information from the internet, verify the time, communicate with other applications, the possibilities are endless.

jBlinky provides this Probe implementations:

## Cruise Control Tray Probe

The CC Tray Probe provides a mean to monitor Continuous Integration Servers. If you have a Jenkins CI server, this probe will require access to the `cc.xml` file. This file 

If you want to read a little bit more about CC Trays, you can take a look at [Monitoring Jenkins](https://wiki.jenkins-ci.org/display/JENKINS/Monitoring+Jenkins).

This probe provides two ways of communicating with the CCTray.

### Retrieving the CCTray unauthenticated
```java
Probe ccTrayProbe = new CCTrayProbe("https://yourdomain/jenkins/cc.xml", new String[] {"job-name"});
new JBlinky().getLight().verifyProbes(ccTrayProbe);
```

### Retrieving the CCTray with Basic Authentication.
```java
Probe ccTrayProbe = new CCTrayProbe("https://yourdomain/jenkins/cc.xml", "username", "password", new String[] {"job-name"});
new JBlinky().getLight().verifyProbes(ccTrayProbe);
```

### Defining a custom name for the CCTray Probe
```java
new CCTrayProbe("My Jenkins Probe!", "https://yourdomain/jenkins/cc.xml", new String[] {"job-name"});
```


**NOTE:** This probe uses `org.springframework:spring-web` for the network communication.

## Time Alarm Probe

This Probe allows the monitoring of a particular time of day. You define a time for the probe to "trigger" and when that time of the day arrives, it sets returns an `IN_PROGRESS` state for the length of that minute.

This probe uses the current time of the computer is hosted.

```java
Probe probe = new TimeAlarmProbe(17, 0, "Time to go home!"); //will turn yellow at 5:00 PM
new JBlinky().getLight().verifyProbes(probe);
```

**NOTE:** If you have a very big amount of probes (more than ~60) to be verified by that light, you could potentially take more than the minute of your Time Alarm and it could potentially skip the trigger.

**NOTE:** This probe uses `org.springframework:spring-web` for the network communication.