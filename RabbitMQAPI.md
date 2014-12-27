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
            // connect a message handler on the endpoint
            e.Handler<MyMessage>(async context =>
                {
                    Console.WriteLine("Received: {0}", context.Message.Text);
                });

            // specify the prefetch count for the RabbitMQ server
            e.PrefetchCount = 32;
        });

The above endpoint adds a message handler for MyMessage, which is just a class. Instead of only a handler, a consumer can be added.

### Consumers

    class MyMessageLogger :
        IConsumer<MyMessage>
    {
        Stream _stream;

        public MyMessageConsumer(string filePath)
        {
            _stream = new FileStream(filePath, FileMode.Append, 
                FileAccess.Write, FileShare.None, bufferSize: 4096,
                useAsync: true);
        }

        public async Task Consume(ConsumeContext<MyMessage> context)
        {
            var bytes = Encoding.UTF8.GetBytes(context.Text);

            await _stream.WriteAsync(bytes, 0, bytes.Length);
        }
    }

The consumer above writes the text of the message to a file, asynchronously using the _WriteAsync_ method. Any async methods can be called, or even composed via middleware, during message consumption.

To connect the consumer to a receive endpoint, the _Consumer_ method is used.
 
    configurator.ReceiveEndpoint(host, "log_queue", e =>
        {
            // connect a consumer with a simple consumer factory method
            e.Consumer(() => new MyMessageLogger(@"c:\log.txt"););
        });

## Middleware

The message log above is an example of how a consumer could be created, but this concern is more directly addressed using middleware. For instance, to write to a log on any message, middleware could be added to the pipeline for either the entire bus, or only the receive endpoint as shown.

    configurator.ReceiveEndpoint(host, "input_queue", e =>
        {
            e.UseLog(Console.Out, async context =>
                string.Format("Message Received: {0}",
                string.Join(",", context.SupportedMessageTypes)));

            // connect a consumer with a default constructor
            e.Consumer<MyMessageConsumer>();
        });

This inserts the _Log_ filter into the consumer message pipeline, so it is invoked before the message consumer. Because it's a filter and part of the pipeline, it can perform real work around the message consumer. Many slick filters can be created, including transaction management, resource tracking, etc.

## Filters

A filter is a middleware component. The log filter above is shown below.
    
    public class LogFilter<T> :
        IFilter<T>
        where T : class, PipeContext
    {
        readonly Func<T, Task<string>> _formatter;
        readonly TextWriter _writer;

        public LogFilter(TextWriter writer, Func<T, Task<string>> formatter)
        {
            _writer = writer;
            _formatter = formatter;
        }

        Task IFilter<T>.Send(T context, IPipe<T> next)
        {
            Task logTask = CreateLogTask(context);

            return Task.WhenAll(logTask, next.Send(context));
        }

        public bool Inspect(IPipeInspector inspector)
        {
            return inspector.Inspect(this);
        }

        async Task CreateLogTask(T context)
        {
            string text = await _formatter(context);

            await _writer.WriteLineAsync(text);
        }
    }

Filters are fully asynchronous, and have full control over the flow in the pipeline. In this example, the file is written to asynchronously at the same time that the message consumer is also being invoked, using the _Task.WhenAll_ method to await both the log task and the _next_ filter in the pipeline (which in this case is the consumer, but could also be another filter).

## Shutting Down

To shut down the bus instance, _Stop_ should be called on the _BusHandle_. Failure to shut down the bus may prevent the process from exiting.
