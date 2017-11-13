# Example with ImageNet models

## Import namespace
```csharp
using SiaNet;
using SiaNet.Application;
using SiaNet.Common;
```

## Select the device CPU or GPU
```csharp
GlobalParameters.Device = CNTK.DeviceDescriptor.CPUDevice;
```

## Configure logging (Optional step)
```csharp
Logging.OnWriteLog += Logging_OnWriteLog;
```

## Declare and load models
```csharp
string imagePath = "path-to-jpeg-or-png-image";
ImageNet app = new ImageNet(ImageNetModel.ResNet50);
app.LoadModel();
```

## Run prediction
```csharp
var predictions = app.Predict(imagePath);
foreach (var item in predictions)
{
   Console.WriteLine("Category: {0}, Score: {1}", item.Name, item.Score);
}
```

# Example with Cifar-10 models
## Import namespace
```csharp
using SiaNet.Application;
using SiaNet.Common;
```

## Declare and load models
```csharp
string imagePath = "path-to-jpeg-or-png-image";
Cifar10 app = new Cifar10(Cifar10Model.ResNet110);
app.LoadModel();
```

## Run prediction
```csharp
var predictions = app.Predict(imagePath);
foreach (var item in predictions)
{
   Console.WriteLine("Category: {0}, Score: {1}", item.Name, item.Score);
}
```

## Event Functions
```csharp
private static void Logging_OnWriteLog(string message)
{
    Console.WriteLine("Log: " + message); ;
}
```