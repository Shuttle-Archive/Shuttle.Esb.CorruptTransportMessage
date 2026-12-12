> [!IMPORTANT]
> This repository has been archived and is no longer maintained. `Shuttle.Esb` has been deprecated and superseded by [Shuttle.Hopper](https://github.com/Shuttle/Shuttle.Hopper); see the [upgrade guide](https://pendel.co.za/upgrade-v21) for details.

# Corrupt Transport Message

```
PM> Install-Package Shuttle.Esb.CorruptTransportMessage
```

## Configuration

```c#
services.AddCorruptTransportMessage(builder => 
{
	builder.Options.MessageFolder = ".\\corrupt-transport-messages"; // default
});
```

The default JSON settings structure is as follows:

```json
{
  "Shuttle": {
    "Modules": {
      "CorruptTransportMessage": {
        "MessageFolder": ".\\folder"
      }
    }
  }
}
```