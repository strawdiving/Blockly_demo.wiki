## Define Blocks
Block definitions描述block的外观和行为，包括文本，颜色，形状以及哪些block可以连接。一旦定义了自定义block，每个平台将以不同的方式加载这些definitions。
使用Blockly Developer Tools是编写此代码的最简单方法。可以使用Blockly Developer Tools定义大部分block，而无需手动创建代码。可以在研究API之后手工编写代码。
高级block可以响应于用户或其他因素，动态地改变其形状。

### JSON format versus JavaScript API
Blockly有两种定义block的方式。JSON格式是跨平台的，因此可以使用相同的代码在Web，Android和iOS上定义block。此外，开发具有不同字词排序的语言时，JSON格式可以简化国际化流程。因此JSON格式是定义block的首选方法。
```javascript
Javascript:
Blockly.Blocks['string_length'] = {
  init: function() {
    this.appendValueInput('VALUE')
        .setCheck('String')
        .appendField('length of');
    this.setOutput(true, 'Number');
    this.setColour(160);
    this.setTooltip('Returns number of letters in the provided text.');
    this.setHelpUrl('http://www.w3schools.com/jsref/jsref_length_string.asp');
  }
};
```
```javascript
JSON
Blockly.Blocks['string_length'] = {
  init: function() {
    this.jsonInit({
      "message0": 'length of %1',
      "args0": [
        {
          "type": "input_value",
          "name": "VALUE",
          "check": "String"
        }
      ],
      "output": "Number",
      "colour": 160,
      "tooltip": "Returns number of letters in the provided text.",
      "helpUrl": "http://www.w3schools.com/jsref/jsref_length_string.asp"
    });
  }
};
```
但是，JSON格式无法定义高级功能，如mutator或validators。Web上的使用这些更复杂功能的blocks，需要使用JavaScript API。
在Web上，使用initJson函数加载JSON格式。这也允许在Blockly网页中混合两种格式。下面是一个主要使用JSON定义的block的示例，但是使用JavaScript API进行扩展以提供动态 tooltip。
```javascript
var mathChangeJson = {
  "message0": "change %1 by %2",
  "args0": [
    {"type": "field_variable", "name": "VAR", "variable": "item"},
    {"type": "input_value", "name": "DELTA", "check": "Number"}
  ],
  "previousStatement": null,
  "nextStatement": null,
  "colour": 230
};

Blockly.Blocks['math_change'] = {
  init: function() {
    this.jsonInit(mathChangeJson);
    // Assign 'this' to a variable for use in the tooltip closure below.
    var thisBlock = this;
    this.setTooltip(function() {
      return 'Add a number to variable "%1".'.replace('%1',
          thisBlock.getFieldValue('VAR'));
    });
  }
};
```
### Block colour
Blockly使用色相饱和度（HSV）颜色模型。饱和度和值被硬编码为Blockly，而Hue是在每个block上定义的。这样可以确保开发人员可以自由选择各种颜色，同时仍保证所有的block都能在视觉上保持一致。它还允许通过简单地调整两个硬编码的饱和度和值常数，使整个Blockly的外观和感觉变化。访问HSV picker找到颜色，输入Blockly的饱和度和值常数（默认值分别为45％和65％），然后根据需要滑动Hue。使用此Hue值作为this.setColour函数的参数。注意英国的拼写。未设置颜色会导致黑色block.

### Statement Connections
用户可以使用nextStatement和previousStatement connectors创建block序列。在Blockly的标准布局中，这些blocks竖直stacked，这些连接在顶部(top)和底部(bottom)。
具有previous connector的block不能具有output connector，反之亦然。
term statement block是指没有值输出的block。
statement block通常将具有previous connection 和next connection。nextStatement和previousStatement连接 can be typed，但标准block不使用此功能。

| block type          | example                                                      | description                                                  |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Next Connection     | ![next_connection](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/next_connection.png)![mouse_click](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/mouse_click.png) | 在block的底部创建一个点，以便在其下方堆叠其他语句。具有next connection但没有previous connection的block通常表示一个事件，并且可以配置为render with a hat。 |
| Previous Connection | ![previous_connection](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/previous_connection.png) | 在block的顶部创建一个缺口，以便它可以作为a stack of statements进行连接。具有previous connection的block不能具有output connection。 |

Next Connection:
``` javascript
// JSON(Untyped):
{
  ...,
  "nextStatement": null,
}

// javascript(Untyped)
this.setNextStatement(true);  // false implies no next connector, the default
```
Previous Connection:
```javascript
//JSON(Untyped):
{
  ...,
  "previousStatement": null,
}

//javascript(Untyped)
this.setPreviousStatement(true);  // false implies no previous connector, the default
```

### Block Output
![block_output](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/block_output.png) block可以具有单个输出，在前缘上表示为male拼图connector。Outputs连接到值输入(value inputs)。具有输出的block通常称为value blocks。
```javascript
//JSON(Untyped):
{
  // ...,
  "output": null,
}
//JSON(Typed):
{
  // ...,
  "output": "Number",
}

//javascript(Untyped)
init: function() {
  // ...
  this.setOutput(true);
}
//javascript(Typed)
init: function() {
  // ...
  this.setOutput(true, 'Number');
}
```
具有output connector的block不能具有previous statement notch缺口

### Block Inputs
block具有一个或多个输入，其中每个输入都是可以以连接（connection）结束的标签和字段的序列。有三种类型的输入，对应以下连接类型：

| block type              | description                                                  |
| ----------------------- | ------------------------------------------------------------ |
| Value input值输入       | 连接到value block的output connection. 数学运算math_arithmeticn block（加法，减法）是具有两个Value input的block的示例。 |
| Statement input语句输入 | 连接到statement block的previous connection. while循环的嵌套部分是Statement input的示例。 |
| Dummy input虚拟输入     | 没有block connection。当block被配置为使用外部值输入时，就像换行。 |


![value_input](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/value_input.png)

带有“repeat”标签和“while”下拉字段的外部value input;带有“do”标签的Statement input

![value_input1](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/value_input1.png) 

没有label和field的内部value input。后面是一个带有“is empty”标签的虚拟输入

JSON格式和JavaScript API使用稍微不同的模型来描述其输入。

### Inputs and Fields in JSON
JSON定义的blocks被构造为内插消息字符串序列（message0，message1，...），其中每个插值令牌（interpolation token ％1，％2，...）是匹配的JSON argsN数组中的一个字段或一个输入端（也是input connector在message内呈现的位置）。这种格式便于国际化。
```javascript
{
  "message0": "set %1 to %2",
  "args0": [
    {
      "type": "field_variable",
      "name": "VAR",
      "variable": "item"
    },
    {
      "type": "input_value",
      "name": "VALUE"
    }
  ]
}
```

![set_to](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/set_to.png)

插值令牌interpolation token必须与args0数组完全匹配：不重复，没有遗漏。令牌可以以任何顺序存在，这允许不同的语言改变 layout of the block。
interpolation token任一侧的文本都被whitespace-trimmed。使用字符％的文本（例如，当引用百分比时）应使用%%，避免被解释为interpolation toke。参数arguments和参数类型的顺序定义shape of the block，更改其中一个字符串可以完全改变block的布局。这对于与英语单词顺序不同的语言尤其重要。考虑一个假设语言，其中“set %1 to %2”需要颠倒为"put %2 in %1"。更改这一个字符串（并将其余的JSON保持不变）导致以下block：

![put_in](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/put_in.png)

#### Args
每个消息字符串与相同数字的args数组配对。例如，message0与args0一起使用，插值令牌（％1，％2，...）指的是args数组的对应项目。每个对象都有一个type字符串, 其余的参数取决于类型：

| Fields         | Inputs          |
| -------------- | --------------- |
| field_input    | input_value     |
| field_dropdown | input_statement |
| field_checkbox | input_dummy     |
| field_colour   |                 |
| field_number   |                 |
| field_angle    |                 |
| field_variable |                 |
| field_date     |                 |
| field_label    |                 |
| field_image    |                 |

每个对象也都有一个alt字段，在Blockly不识别对象的type的情况下，将使用alt对象。例如，如果将名为field_time的新字段添加到Blockly，则使用此字段的block可以使用alt为旧版本的Blockly定义一个field_input后备版本：
```javascript
{
  "message0": "sound alarm at %1",
  "args0": [
    {
      "type": "field_time",
      "name": "TEMPO",
      "hour": 9,
      "minutes": 0,
      "alt":
        {
          "type": "field_input",
          "name": "TEMPOTEXT",
          "text": "9:00"
        }
    }
  ]
}
```
alt对象可能有自己的alt对象，从而允许chaining，最终，如果Blockly无法在args0数组中创建一个对象（在尝试任何alt对象之后），那么该对象就被简单地跳过。
如果消息字符串以不被包含在输入内的文本或字段结尾，则虚拟输入将自动添加到block的末尾。因此，如果block上的最后一个输入是虚拟输入，那么它可以从args数组中省略，并且不需要插入(interpolation)到message中。尾部虚拟输入的自动添加允许翻译者更改message，而无需修改JSON的其余部分。