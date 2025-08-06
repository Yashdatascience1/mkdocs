## Architecture Diagram

Below is a flowchart of the model architecture:



```mermaid
graph LR
    A["Input Layer\nShape: (28, 28, 1)"] --> B["Conv2D\n32 filters, 3x3"]
    B --> C["MaxPooling\n2x2"]
    C --> D["Conv2D\n64 filters, 3x3"]
    D --> E["MaxPooling\n2x2"]
    E --> F["Flatten"]
    F --> G["Dense\n128 units, ReLU"]
    G --> H["Dense\n10 units, Softmax"]
```