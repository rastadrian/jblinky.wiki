## USB Device Support
jBlinky currently supports this lights:

* [Delcom Gen2 Usb Light](https://www.delcomproducts.com/productdetails.asp?productnum=904008)
* [DreamCheeky WebMail Notifier](http://dreamcheeky.com/webmail-notifier)

## USB Device Specifications

The jBlinky library requires USB Light device specifications so it can identify the connected lamps on the computer.

By default, jBlinky is expecting the `jblinky-devices` module to be part of your dependencies, which would add all the `UsbLight` implementations (e.g. `DelcomGen2Light`, `WebmailNotifier`, etc.) on the `com.rastadrian.jblinky.devices` package to your classpath. 

JBlinky will scan the package looking for `UsbLight` implementations, they will be registered as available USB specifications and the USB scanning process will look for them connected into the computer.

All of this can be configured however. If you don't want to use the provided `UsbLight` implementations, you can avoid adding the `jblinky-devices` module into your project.

### Create your own Usb Light specification

You just need to create a class that `extends UsbLight` and annotate it with the `@UsbRegistry` annotation.

The annotation will provide meta data about the USB device which is mostly required while comparing connected USB devices.

Implementing the interface requires a very intimate knowledge of the USB light, you will need to know the control sequences and the communication request information.

```java
@UsbRegistry(vendorId = yourDeviceVendorId, productId = yourDeviceProductId)
public class FooBarLight extends UsbLight {

    @Override
    public void success() {
        //request the light to turn green
    }

    @Override
    public void failure() {
        //request the light to turn red
    }

    @Override
    public void off() {
        //request the light to turn off
    }
    
    ...
}
```
To actually communicate with the device, it is recommended that you use the UsbCommunicationHandle. To do so, just call the protected method `sendMessage(byte[])` that is provided to your `UsbLight`.

```java
@Override
public void success() {
    byte[] message = //the required message to turn the light green
    sendMessage(message);
}
```
This allows flexibility, so if a different USB communications handler library is implemented, the lights communication is routed to it automatically.

### Using your own USB Light specifications

JBlinky provides two ways of using your own `UsbLight` implementations: 

* You can provide your own package and jBlinky will scan it and look for classes that `extend UsbLight`.

```java
Light light = new JBlinky("com.foo.bar.devices").getLight();
light.success(); //turn green!
```

* If you want to avoid the package scan, you could also send an explicit list of `UsbLight` classes.
```java
List<UsbLight> lightSpecifications = new ArrayList<>();
lightSpecifications.add(new FooBarLight());
lightSpecifications.add(new FooBarBazLight());

Light light = new JBlinky(lightSpecifications).getLight();
light.success(); //turn green!
```