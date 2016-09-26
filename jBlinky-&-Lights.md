This pages covers different usages of the jBlinky library and explains the functionality of the lights.

## Lights

### Probe Verification

```java
new JBlinky().getLight().verifyProbes(probe1, probe2, probe3, ...);
```

The Probe Verification process is an indefinitely running scheduled task that iterates through the light's Probes and performs the Probe's `verify()` method on them. Every Probe has to return a `Status` report, which includes the Probe's current `State`. 

* If the Probe's state is `SUCCESS`, the process continues to the next Probe. 
* If a Probe returns a `WARNING` or `IN_PROGRESS` state, it will stay and re-verify the Probe 3 times, if the Probe is still on one of those states at the third attempt, the process will move on and continue to the next Probe. 
* If a Probe returns a `FAILURE` state, the verification will halt, stay and verify that Probe until the Probe returns a non `FAILURE` state.

**Probe Verification Callback**

The process also allows you to provide a callback and get notified every time a Probe gets verified.

```java
TimeAlarmProbe probe1 = new TimeAlarmProbe(12, 0, "Lunch Time!");
...
ProbeCallback callback = new ProbeCallback() {
    public void onProbesUpdated(Map<String, Status> probeStatus) {
        //do something!
    }
};
new JBlinky().getLight().verifyProbes(callback, probe1, probe2, ...);
```

Every time a Probe is verified, the `onProbesUpdated()` method will be triggered which will provide you a map containing the Probe's name and the most current `Status` report of that Probe.