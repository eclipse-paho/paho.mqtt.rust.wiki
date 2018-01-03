The Rust MQTT library supports two client interfaces, an Asynchronous (non-blocking) API and a Synchronous (blocking) API. The synchronous client is actually just a convenience wrapper around the asynchronous one.

The full source code for this example is at: [sync_publish.rs](https://github.com/eclipse/paho.mqtt.rust/blob/master/examples/sync_publish.rs)

The synchronous publisher is the simplest of MQTT clients. The steps required are as follows:
1. Create an instance of a client.
2. Connect to the server/broker.
3. Create and publish a message (repeat as many times as necessary)
4. Disconnect from the broker.

## Creating a synchronous client

To create a synchronous client, use `mqtt::Client::new()`. At a minimum, this requires a URI for the broker, but could also take a full set of creation options. We will show those later, but for now, let's assume that there's a broker running on localhost that we will use. So we can say:
```
  let cli = mqtt::Client::new("tcp://localhost:1883").unwrap();
```

The MQTT URI is in the form of _\<protocol\>://\<host\>:\<port\>_, where the protocol is either _tcp_ for a standard connection or _ssl_ for a secure one. The host can be specified as an IP address or domain name, and the port is an integer number, where 1883 is the standard IANA port number for TCP connections, and 8883 is standard for SSL connections.

_Client::new_ returns a Rust `Result` object to indicate success or failure of the call. The call doesn't perform any network I/O, it just sets up internal data structures, so is unlikely to fail. In that case we can `unwrap` the result to get the client object. More complex clients that use persistence could fail, so we might want to get in the habit of checking the return for errors and handling them - or at least reporting a clear error message, like:
```
let cli = mqtt::Client::new("tcp://localhost:1883").unwrap_or_else(|err| {
    println!("Error creating the client: {:?}", err);
    process::exit(1);
});
```
## Connecting to the broker

Once we have a client we can use it to connect to the broker using the _connect_ function. Like _new_ this can take a set of options, but for now we can use the defaults by specifying the Rust _Option_ enumeration value of **None**:
```
if let Err(err) = cli.connect(None) {
    println!("Unable to connect: {:?}", err);
    process::exit(1);
}
```
This is a blocking network call, and won't return until the connection has succeeded or failed. It can fail for all the normal reasons that network connections fail: the server is down, it's unreachable, the name can't be resolved, there are security restrictions, etc. So it is imperative that a failed connection is handled properly. In a real system, it could be retried for a while. Here we just report the error and exit the application.

Since _connect_ doesn't return anything useful on success (just the unit value), we only pattern match for the error and use it to report the failure to the user.

## Creating and publishing messages

When the client is connected we can start creating and publishing messages. An MQTT message has four fields that can be set by the application:
* Topic - This is a UTF-8 string which the subscriber can match to receive messages.
* Payload - Any arbitrary binary buffer.
* QoS - The quality of service 0, 1, or 2.
* Retained - Whether the broker should hold the last message published on the topic.

