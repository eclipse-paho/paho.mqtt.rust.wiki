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
