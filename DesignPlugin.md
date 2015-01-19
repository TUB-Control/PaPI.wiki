# Design Guide Plugin development

## How to ...
### ... start

It is recommended to use a given a template as entry point for the development of an own plugin. The template files can be found in `papi/plugin/templates`.

* `IOP_DPP_template.py` - template for the development of IO-Plugins or Data Processing Plugin. 
* `visual_template.py` - template for the development of visual Plugin.

The plugins are written in python 3.4. For the development you can use this tools:
* Editor with syntax highlighting
* PyCharm

### ... create a Block
Blocks are use to collect all signals created by the same source. An entire block and or a single signal can be subscribed by other plugins e.g. a plot.

It is necessary to imports this objects:
```python
from papi.data.DPlugin import DBlock
from papi.data.DSignal import DSignal
```

In the following we gonna create a Block with the name `Source`. In the next step a signal named `Step` is created and added to the previous created Block. At the end the PaPI-backend will be informed and the Block can be used by other plugins. It is **very important** to know that the PaPI-backend only knows the last blocks sent by `send_new_block_list`. Previous sent block will be deleted.

```python
def start_init(self, config=None):
   self.block = DBlock('Source')
   signal = DSignal('Step')
   self.block.add_signal(signal)
   self.send_new_block_list([block])
```

### ... create Parameter

Parameters are used to enable an external control for a plugin.

It is necessary to imports this objects:
```python
from papi.data.DParameter import DParameter
```

At first three parameters are created and the PaPI-backend gets informed.
To limit possible user entries for the third parameter a regex was defined 
```python
def start_init(self, config=None):
   self.para1 = DParameter('ParameterName1',default=0)
   self.para2 = DParameter('ParameterName2',default=0)
   self.para3 = DParameter('ParameterName3',default=0, Regex='^(1|0){1}$')
   self.send_new_parameter_list([self.para1, self.para2, self.para2])
```

### ... process new data

The function ```execute``` is called by the PaPI backend with a currently received data set.
Data is a dictionary with an entry 't' which contains the time vector. The other entries are data vectors. To determine the data source the corresponding block_name is given for a single execute step.

```python
def execute(self, Data=None, block_name = None):
   time = Data['t']

   for key in Data:
      if key != 't':
         data = Data[key]


```

### ... to react to parameter changes
The ```set_parameter``` is always called when a parameter is changed. To determine the modified parameter the parameter's name is given as ```name```, of course the new value is also given as ```value```.
The value is always from type `string` that means it may be necessary to cast the string as float, or int.

```python
def set_parameter(self, name, value):

   if name == 'ParameterName1':
      print(name + " --> " + str(value));

   if name == 'ParameterName2':
      new_int = int(float(value))
      print(name + " --> " + str(new_int))

   if name == 'ParameterName3':
      if int(float(value)) == int('1'):
         print(name + " --> " + " True ")
      else:
         print(name + " --> " + " False ")

```
