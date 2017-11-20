## Import the namespaces for this example
```csharp
using SiaNet;
using SiaNet.Common;
using SiaNet.Model;
using SiaNet.Model.Layers;
using SiaNet.Model.Optimizers;
```
## Select the device CPU or GPU
```csharp
GlobalParameters.Device = CNTK.DeviceDescriptor.CPUDevice;
```

## Configure logging (Optional step)
```csharp
Logging.OnWriteLog += Logging_OnWriteLog;
```
## Create new instance of the sequential model
```csharp
Sequential model = new Sequential();
```

## Configure the training callbacks
```csharp
model.OnEpochEnd += Model_OnEpochEnd;
```

## Build XOR dataset
```csharp
XYFrame trainData = new XYFrame();

/*
//One approach of building dataset
trainData.Add(new List<float>() { 0, 0 }, 0);
trainData.Add(new List<float>() { 0, 1 }, 1);
trainData.Add(new List<float>() { 1, 0 }, 1);
trainData.Add(new List<float>() { 1, 1 }, 0);
trainData.YFrame.OneHotEncode();
*/
            
//Second approach
trainData.XFrame.Add(0, 0); trainData.YFrame.Add(0);
trainData.XFrame.Add(0, 1); trainData.YFrame.Add(1);
trainData.XFrame.Add(1, 0); trainData.YFrame.Add(1);
trainData.XFrame.Add(1, 1); trainData.YFrame.Add(0);
trainData.YFrame.OneHotEncode();
```

## Build the model by stacking various neural network layers
```csharp
model = new Sequential();
model.Add(new Dense(dim: 2, shape: 2, act: OptActivations.ReLU));
model.Add(new Dense(dim: 2));
```

## Compile the model and train
```csharp
model.Compile(OptOptimizers.SGD, OptLosses.CrossEntropy, OptMetrics.Accuracy);
model.Train(trainData, 100, 2);
```

## Event Functions

```csharp
private static void Model_OnEpochEnd(int epoch, uint samplesSeen, double loss, Dictionary<string, double> metrics)
{
   Console.WriteLine(string.Format("Epoch: {0}, Loss: {1}, Acc: {2}", epoch, loss, metrics.First().Value));
}
```