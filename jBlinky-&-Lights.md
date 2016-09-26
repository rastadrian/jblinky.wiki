This pages covers different top-level configurations of the jBlinky library and explains usage and functionality of the lights.
## JBlinky

### USB Communication Handle

The USB Communication Handle is the component that performs the native USB data transfer between the Java Runtime and the physical computer.

By default, jBlinky uses the [usb4java](http://usb4java.org/quickstart/libusb.html) as the USB communication handler (the project's class is `LibUsbHandle`), this is interfaced however and it can be overriden to implement your own USB communication handle.

You would just need to implement the `UsbCommunicationHandle` interface and provide it as a parameter on the jBlinky's constructor.

```java
UsbCommunicationHandle usbCommHandle = new MyOwnUsbHandle();
Light light = new JBlinky(usbCommHandle).getLight();
light.success(); // turn green on your own terms!
```

## Lights

### Use Cases

#### Multiple lights for the same Probes
Assuming that you have two lights connected and 4 different probes, you are required to monitor the same probes on both lights:

```java
//all lights should verify the same probes
Probe probe1 = new FooProbe();
Probe probe2 = new BarProbe();
Probe probe3 = new FooBarProbe();
Probe probe4 = new FooBarBazProbe();

List<Light> lights = new JBlinky(probe1, probe2, probe3, probe4).getLights();

for (Light light : lights) {
    new Thread(light::verifyProbes).start();
}
```
**NOTE:** This also assumes that spawning new `Thread`s is allowed in your application.

The jBlinky constructor allows you to provide all the probes and it assigns them to the lights upon discovery.

#### Multiple lights with different Probes
Assuming that you have two lights and 4 different probes and it is required that the first light monitors the first two probes and the second light the last 2 probes:

```java
//probe1 & probe2 should be monitored by light1
Probe probe1 = new FooProbe();
Probe probe2 = new BarProbe();

//probe3 & probe4 should be monitored by light2
Probe probe3 = new FooBarProbe();
Probe probe4 = new FooBarBazProbe();

List<Light> lights = new JBlinky().getLights();
Light light1 = lights.get(0);
Light light2 = lights.get(1);

new Thread(() -> light1.verifyProbes(probe1, probe2)).start();
new Thread(() -> light2.verifyProbes(probe3, probe4)).start();
```
**NOTE:** This also assumes that spawning new `Thread`s is allowed in your application.

### Probe Verification

```java
new JBlinky().getLight().verifyProbes(probe1, probe2, probe3, ...);
```

The Probe Verification process is an indefinitely running scheduled task that iterates through the light's assigned Probes and performs the Probe's `verify()` method on them. Every Probe has to return a `Status` report, which includes the Probe's current `State`. 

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