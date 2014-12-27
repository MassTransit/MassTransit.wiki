# MassTransit Configuration

In MassTransit 3, a bus can have any number of receive endpoints (or none at all), as well as a default 

## Bus Configurator

To configure a bus using RabbitMQ, the configuration syntax below is used:

    var busControl = Bus.Factory.CreateUsingRabbitMQ(configurator =>
    {
        // the bus configuration goes inside here
    });

Once configured, the bus is started using the busControl, which returns a _BusHandle_. The handle is later used to stop the bus instance. 

_The start and stop of a bus instance was changed in MassTransit 3, making it less likely that a developer will unintentionally dispose of a bus during processing._

    var busHandle = await bus.Start(cancellationToken);

Nearly every method is MassTransit 3 is asynchronous, so use of the await keyword is frequent. Get used to it, messaging is asynchronous programming!

Now that the bus is started, it can be used to send messages to endpoints, etc.

    IBus bus = busControl; // a bus control can be assigned to IBus

    var destinationAddress = new Uri("rabbitmq://localhost/test/input_queue");
    var destination = await bus.GetSendEndpoint(destinationAddress);

    var message = new MyMessage { Text = "Hello, World."};
    await destination.Send(message);

The above code shows how the _IBus_ interface is used to retrieve an endpoint by address, and use that endpoint to send a message.


## Host Configuration

To specify the RabbitMQ host for the bus, the _Host_ method is used. A host address can include the host, port, and virtual host path of the RabbitMQ server. For example:

	var hostName = new Uri("rabbitmq://localhost/test");

    var host = configurator.Host(hostName, h =>
        {
            // these are the default values shown for completeness only
            h.Username("guest");
            h.Password("guest");
        });

This would connect to the RabbitMQ broker running on the local machine and select the _test_ virtual host. The _Host_ method returns a reference to the configured host, which can be used to specify the host for receive endpoints that are created.

## Receive Endpoint

To receive messages on a queue, a _receive endpoint_ is created. To configure a receive endpoint, the _ReceiveEndpoint_ method is used.

    configurator.ReceiveEndpoint(host, "input_queue_name", e =>
        {
            // register a message handler on the endpoint
            e.Handler<MyMessage>(async context =>
                {
                    Console.WriteLine("Received: {0}", context.Message.Text);
                });

            // specify the prefetch count for the RabbitMQ server
            e.PrefetchCount = 32;
        });

## Shutting Down

To shut down the bus instance, _Stop_ should be called on the _BusHandle_. Failure to shut down the bus may prevent the process from exiting.
