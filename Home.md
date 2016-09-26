Welcome to the jBlinky wiki!

## jBlinky

jBlinky is a library that allows you to easily set up a CI build light. It uses the [usb4java](http://usb4java.org/quickstart/libusb.html) as the USB communication handler by default (although it can be overridden!). JBlinky provides access to the lights so you can manually handle them or it provides a small orchestration called **Probe Verification**.

_Access the lights and do your own logic:_
```java
Light light = new JBlinky().getLight();
boolean success = doSomething();
if(success) {
    light.success();
} else {
    light.failure();
}
```

_Provide probes to the light and let the light monitor the probes indefinitely:_
```java
Light light = new JBlinky().getLight();
//the verifyProbes method blocks the thread!
light.verifyProbes(new TimeAlarmProbe(12, 0, "Time to lunch!"));
```

_You could also send multiple probes and the light will iterate through them every second indefinitely:_
```java
Light light = new JBlinky().getLight();
TimeAlarmProbe probe1 = new TimeAlarmProbe(12, 0, "Time to lunch!");
TimeAlarmProbe probe2 = new TimeAlarmProbe(17, 0, "Time to go home!");         
light.verifyProbes(probe1, probe2);
```

## Probes

## Devices

## Logging

jBlinky uses the [SLF4J](http://www.slf4j.org/manual.html) to allow the implementor (you!) to decide what logging framework you want to use. 

For more detailed information on how to integrate a logging framework in your project and start reading the guts of the jBlinky library, here's the [jBlinky Logging page](https://github.com/rastadrian/jblinky/wiki/jBlinky-Logging).

On the other hand, if you are not interested on getting jBlinky internals on your console it's all right, SLF4J will default to NOP (No Operation) and you won't see any logs from the library, you are free to carry on!
 