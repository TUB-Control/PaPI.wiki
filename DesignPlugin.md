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

It is also possible