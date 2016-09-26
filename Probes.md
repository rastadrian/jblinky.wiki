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

**NOTE:** If you have a very big amount of probes (more than ~60) to be verified by that light, you could potentially take more than the minute of your Probe's time and skip the trigger.

**NOTE:** This probe uses `org.springframework:spring-web` for the network communication.

## Custom Probes

You are more than welcome to create your own Probe implementations. All you have to do is to create a class that `implements Probe` and fill the `verify()` method.

```java
public class FooProbe implements Probe {

    @Override
    public String getName() {
        return "The Foo Probe";
    }

    @Override
    public Status verify() {
        boolean isEverythingGood;
        //go and verify that something is good.
        if(isEverythingGood) {
            return new Status(State.SUCCESS, new String[] {"Everything is all right, carry on!"});
        } else {
            return new Status(State.FAILURE, new String[] {"Something very wrong is happening, please fix it!"});
        }
    }
}
```

The Light in charge of verifying your Probe will perform the `verify()` method and analyze the `Status` report that is returned. The `Status` report contains the `State` of the Probe and a list of messages detailing the status of the Probe.

To use it, you can just send it like the rest:

```java
Probe probe = new FooProbe();
new JBlinky().getLight().verifyProbes(probe);
```