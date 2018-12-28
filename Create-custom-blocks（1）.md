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
**lastDummyAlign0** 
在极少数情况下，自动创建的尾部虚拟输入需要“RIGHT”或“CENTER” 对齐。如果未指定，则默认为“LEFT”。
在下面的示例中，message0是“send email to %1 subject %2 secure %3”，Blockly自动添加第三行的虚拟输入。将lastDummyAlign0设置为“RIGHT”强制此行右对齐。

![dummyAlign0](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/dummyAlign0.png)

**message1, args1, lastDummyAlign1**
一些block自然分为两个或更多个单独的部分。考虑这个有两行的repeatblock：

![repeatBlock](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/repeatBlock.png)

如果使用单个消息描述此block，则message0属性将为“repeat％1 times％2 do％3”。 这个字符串对于翻译来说是尴尬的，很难解释％2是什么意思。在某些语言中，甚至不需要％2虚拟输入。并且可能有多个block希望共享第二行的文本。更好的方法是让JSON使用多个message和args属性：
```javascript
{
  "type": "controls_repeat_ext",
  "message0": "repeat %1 times",
  "args0": [
    {"type": "input_value", "name": "TIMES", "check": "Number"}
  ],
  "message1": "do %1",
  "args1": [
    {"type": "input_statement", "name": "DO"}
  ],
  "previousStatement": null,
  "nextStatement": null,
  "colour": 120
}
```
任何数量的message，args和lastDummyAlign属性可以以JSON格式定义，从0开始按顺序递增。Block Factory无法将消息分割成多个部分，但手动进行操作非常简单。

### Inputs and Fields in Javascript
JavaScript API对于每种输入类型都有一个include方法：
``` javascript
this.appendDummyInput()
    .appendField('for each')
    .appendField('item')
    .appendField(new Blockly.FieldVariable());
this.appendValueInput('LIST')
    .setCheck('Array')
    .setAlign(Blockly.ALIGN_RIGHT)
    .appendField('in list');
this.appendStatementInput('DO')
    .appendField('do');
```
![foreach](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/foreach.png)

每个方法都可以使用供code generators使用的标识符字符串。虚拟输入很少需要引用，标识符通常不设置。
如上所述，每个方法通过method chaining返回输入对象来进行配置。有三个功能用于配置输入：

|                                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| setCheck    input.setCheck('Number');                        | 此可选功能用于connected inputs的类型检查。如果给出一个null的参数，默认值，则该输入可能连接到任何block。 |
| setAlign  input.setAlign(Blockly.ALIGN_RIGHT);               | 此可选功能用于对齐字段。有三个自我描述的值可以作为参数传递给这个功能Blockly.ALIGN_LEFT, Blockly.ALIGN_RIGHT和 Blockly.ALIGN_CENTRE，默认左对齐 |
| appendField  input.appendField('hello');     ![hello](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/hello.png)| 一旦创建了一个输入并将其附加到具有appendInput的block中，可以选择将任意数量的字段附加到输入。这些字段通常用作标签来描述每个输入是干什么的。最简单的字段元素是文本。Blockly的惯例是使用所有小写的文字，除了正确的名称（例如Google，SQL）。     输入行可以包含任意数量的字段元素。多个appendField调用可以链接在一起，以便有效地将多个字段添加到同一个输入行。appendField（'hello'）调用实际上是使用显式FieldLabel构造函数的快捷方式：appendField（newBlockly.FieldLabel（'hello'））。唯一希望使用构造函数的时候是指定类名时，以便使用CSS规则对文本进行样式化。 |
| input.appendField('hello').appendField(new Blockly.FieldLabel('Neil', 'person')); ![hello1](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/hello1.png) | |

### Inline vs. External
block input可以呈现为外部或内部。

![inline](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/inline.png) 

block定义可以指定一个可选的布尔值来控制输入是否是内联的。如果为false，则任何值输入将为外部（例如左侧block）。如果为true，那么任何值输入将是内联的（例如上面的正确的block）。
```javascript
//JSON
{
  // ...,
  "inputsInline": true
}
//Javascript
init: function() {
  // ...
  this.setInputsInline(true);
}
```
如果没有定义，那么Blockly将使用一些启发式来猜测哪种模式是最好的。假设Blockly能做出正确的选择，这个字段未定义是可取的，因为不同的语言翻译可以自动地具有不同的模式。如JSON example of "set %1 to %2" (external inputs) and "put %2 in %1" (inline inputs) 。当block可能有小的输入（如数字）时，使用内联输入。如果启用了collapse配置，用户可以通过上下文菜单切换此选项（如果工具箱具有category时默认为true）。

### Fields
字段定义block中的UI元素。这些包括字符串标签，图像和文字数据（如字符串和数字）的输入。最简单的例子是math_number block，一个field_input（web）键入一个数字。大多数字段都有一个名称字符串，用于在代码生成期间引用它们。![math_number](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/math_number.png) 

### Label
标签字符串为其他字段和输入提供上下文。
```javascript
//JSON
{
  "type": "example_label",
  "message0": "a label %1 and another label",
  "args0": [
    {
      "type": "input_dummy"
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_label'] = {
  init: function() {
    this.appendDummyInput()
        .appendField(new Blockly.FieldLabel('a label'));
    this.appendDummyInput()
        .appendField('and another label');
  }
};
```
![label](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/label.png) 

appendField接受FieldLabel和更常见的字符串来创建标签。
当明确添加时，作者可以包含一个CSS样式名称，以自定义Blockly for Web上的视图。
```javascript
//JSON
{
  "type": "example_styled_label",
  "message0": "%1",
  "args0": [
    {
      "type": "field_label",
      "text": "Styled label",
     ** "class": "style-name"**
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_styled_label'] = {
  init: function() {
    this.appendDummyInput()
        .appendField(new Blockly.FieldLabel('Styled label', 'style-name'));
  }
};
```
![styledLable](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/styledLable.png) 

### Image
像标签一样，图像通常是静态指示符，而不是输入字段。![image](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/image.png) 

```javascript
//JSON
{
  "type": "example_image",
  "message0": "image: %1",
  "args0": [
    {
      "type": "field_image",
      "src": "https://www.gstatic.com/codesite/ph/images/star_on.gif",
      "width": 15,
      "height": 15,
      "alt": "*"
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_labels'] = {
  init: function() {
    this.appendDummyInput()
        .appendField("image:")
        .appendField(new Blockly.FieldImage("https://www.gstatic.com/codesite/ph/images/star_on.gif", 15, 15, "*"));
  }
};
```
使用图像URL和所需的高度和宽度创建FieldImage对象。图像将被缩放到指定的尺寸内，同时保留宽高比。block将根据需要扩展以适应图像。可选的第四个参数指定blockcollapsed时使用的替代文本。图像URL可以是相对的。在Web上，配置Blockly.pathToBlockly以指定Blockly的根目录。

### Text Field
允许用户输入文本。可选地，JavaScript FieldTextInput构造函数还可以采用第二个参数，该参数将成为验证函数或change handler。有关用户输入被重写的示例，请参阅math_number。默认情况下，文本输入输入被拼写检查，但可以选择关闭：![textField](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/textField.png) 

```javascript
//JSON
{
  "type": "example_nospellcheck",
  "message0": "no spell check: %1",
  "args0": [
    {
      "type": "field_input",
      "name": "FIELDNAME",
      "text": "default text",
      "spellcheck": false
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_nospellcheck'] = {
  init: function() {
    var textInput = new Blockly.FieldTextInput('default text');
    textInput.setSpellcheck(false);
    this.appendDummyInput()
        .appendField("text input:");
        .appendField(textInput, 'FIELDNAME');
  }
};
```
### Drop-down Field
下拉列表的的项目列表由a list of two-part lists两部分列表的列表指定。每个内部列表的第一个项目是人可读的名称，第二个是item identifier字符串。在Blockly for Web中，如果所有人类可读的字符串共享一些前缀或后缀，则这些字符串将在下拉列表之前或之后作为标签提取。这允许前缀/后缀标签位置label place适应语言惯例。

![dropdownField](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/dropdownField.png) 

```javascript
//JSON
{
  "type": "example_dropdown",
  "message0": "drop down: %1",
  "args0": [
    {
      "type": "field_dropdown",
      "name": "FIELDNAME",
      "options": [
        [ "first item", "ITEM1" ],
        [ "second item", "ITEM2" ]
      ]
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_dropdown'] = {
  init: function() {
    this.appendDummyInput()
        .appendField('drop down:');
        .appendField(new Blockly.FieldDropdown([
                       ['first item', 'ITEM1'],
                       ['second item', 'ITEM2']
                     ]),
                     'FIELDNAME');
  }
};
```
### Checkbox Field
提供布尔输入。![checkbox](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/checkbox.png) 可选地，FieldCheckbox构造函数也可以采用第二个参数，该参数将成为验证函数或更改处理程序。
```javascript
//JSON
{
  "type": "example_checkbox",
  "message0": "checkbox: %1",
  "args0": [
    {
      "type": "field_checkbox",
      "name": "FIELDNAME",
      "checked": true
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_checkbox'] = {
  init: function() {
    this.appendDummyInput()
        .appendField('checkbox:');
        .appendField(new Blockly.FieldCheckbox('TRUE'), 'FIELDNAME');
  }
};
```
### Variable Field
另一个field元素是可变选择菜单。该字段定义要使用的默认变量名称（在这种情况下为'x'）。如果省略此名称，该变量将是一个新的唯一变量（例如'i'，'j'，'k'...）。

![variableField](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/variableField.png) 

```javascript
//JSON
{
  "type": "example_variable",
  "message0": "variable: %1",
  "args0": [
    {
      "type": "field_variable",
      "name": "FIELDNAME",
      "variable": "x"
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_variable'] = {
  init: function() {
    this.appendDummyInput()
        .appendField('variable:');
        .appendField(new Blockly.FieldVariable('x'), 'FIELDNAME');
  }
};
```
### Colour Picker Field
允许用户从程序员提供的一组不透明颜色中进行选择。

![colorPicker](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/colorPicker.png) 

可选地，JavaScript FieldColour构造函数也可以采用第二个参数，该参数成为验证函数或更改处理程序。
```javascript
//JSON
{
  "type": "example_colour",
  "message0": "colour picker: %1",
  "args0": [
    {
      "type": "field_colour",
      "name": "FIELDNAME",
      "colour": "#ff0000"
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_colour'] = {
  init: function() {
    this.appendDummyInput()
        .appendField('colour picker:');
        .appendField(new Blockly.FieldColour('#ff0000'), 'FIELDNAME');
  }
};
```
在Web Blockly中，可以全局设置所有颜色选择器中显示的颜色选项和列数：
```javascript
Blockly.FieldColour.COLOURS = ['#f00','#0f0','#00f','#000','#888','#fff'];
Blockly.FieldColour.COLUMNS = 3;
```
或者，可以给个人颜色选择器提供自定义选择：
```javascript
var colour = new Blockly.FieldColour('#ff0000');
colour.setColours(['#f00','#0f0','#00f','#000','#888','#fff']).setColumns(3);
input.appendField(colour, 'COLOUR');
使用任何CSS兼容格式的颜色列表，包括＃f00，＃ff0000或rgb（255，0，0）。
```
### Number Field
数字字段提供数字输入和验证。![numberField](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/numberField.png) 

```javascript
//JSON
{
  "type": "example_number",
  "message0": "number: %1",
  "args0": [
    {
      "type": "field_number",
      "name": "FIELDNAME",
      "value": 100
"min": -128,
      "max": 127,
      "precision": 1
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_number'] = {
  init: function() {
    this.appendDummyInput()
        .appendField("number:");
        .appendField(new Blockly.FieldNumber('100',-128, 127, 1), 'FIELDNAME');
  }
};
```
使用其他参数，可以通过多种方式限制数字输入。范围可以由最小值和最大值约束。设置精度（通常为10的幂）强制值之间的最小步长。也就是说，用户的值将四舍五入到最接近的精度倍数。从精度推断出最低有效位数。可以通过选择整数精度来强制整数值。
可选地，JavaScript FieldNumber构造函数也可以获取成为验证函数或更改处理程序的第五个参数。

### Angle Field
以图形呈现UI,选择一个角度。

![angleField](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/angleField.png) 

默认情况下，从0°（包括）到360°（独占）逆时针，向右0°，顶端90°。超出的值被包装在这个比例上。使用键盘可以输入任何角度（均匀分数），但用鼠标选择的角度将rounded to 15°。
可选地，JavaScript FieldAngleInput构造函数也可以采用第二个参数，该参数将成为验证函数或更改处理程序。
在Web版本中，可以通过field_angle.js中的常量来定制数字到表示角度的范围和映射。在共享保存的工作空间的所有Blockly版本中，这样的定制应该是相同的。
```javascript
//JSON
{
  "type": "example_angle",
  "message0": "angle: %1",
  "args0": [
    {
      "type": "field_angle",
      "name": "FIELDNAME",
      "angle": "90"
    }
  ]
}
```
```javascript
//Javascript
Blockly.Blocks['example_angle'] = {
  init: function() {
    this.appendDummyInput()
        .appendField('angle:');
        .appendField(new Blockly.FieldAngle(90), 'FIELDNAME');
  }
};
```
### Tooltips
当用户将鼠标悬停在block上时，工具提示即可提供帮助。如果文本很长，它将自动wrap。在JavaScript API中，工具提示也可以定义为一个函数，而不是静态字符串。这允许动态帮助。选择了哪个下拉选项，而工具提示据此更改的示例，请参阅math_arithmetic。
```javascript
//JSON
{
  // ...,
  "tooltip": "Tooltip text."
}
```
```javascript
//Javascript
init: function() {
  this.setTooltip("Tooltip text.");
}
```
```javascript
//Javascript
Blockly.Blocks['math_arithmetic'] = {
  init: function() {
    // ...
    // Assign 'this' to a variable for use in the tooltip closure below.
    var thisBlock = this;
    this.setTooltip(function() {
      var mode = thisBlock.getFieldValue('OP');
      var TOOLTIPS = {
        'ADD': Blockly.Msg.MATH_ARITHMETIC_TOOLTIP_ADD,
        'MINUS': Blockly.Msg.MATH_ARITHMETIC_TOOLTIP_MINUS,
        'MULTIPLY': Blockly.Msg.MATH_ARITHMETIC_TOOLTIP_MULTIPLY,
        'DIVIDE': Blockly.Msg.MATH_ARITHMETIC_TOOLTIP_DIVIDE,
        'POWER': Blockly.Msg.MATH_ARITHMETIC_TOOLTIP_POWER
      };
      return TOOLTIPS[mode];
    });
  }
};
```
### Help URL
block可以具有与它们相关联的帮助页面。 Blockly for Web的用户可以通过右键单击该block并从上下文菜单中选择“帮助”。如果该值为null，那么菜单将变灰。使用JavaScript API，block可以指定一个函数，而不是一个返回URL字符串的静态字符串，从而允许动态帮助。
```javascript
//JSON
{
  // ...,
  "helpUrl": "https://en.wikipedia.org/wiki/For_loop"
}
```
```javascript
//Javascript
init: function() {
  // ...
  this.setHelpUrl('https://en.wikipedia.org/wiki/For_loop');
}
```
### Change Validator
block有change listener functions，当工作空间有任何更改时（包括与block无关的那些）调用。主要用于在工作区外设置block的警告文本或类似的用户通知。
该函数通过调用setOnChange（带一个函数）来添加，如果您打算在所有平台上使用该函数，可以在初始化期间或通过JSON扩展完成该功能。
```javascript
//JSON
{
  // ...,
  "extensions":["warning_on_change"],
}
```
```javascript
//Javascript
Blockly.Blocks['block_type'] = {
  init: function() {
    // ...
    setOnChange(
function(changeEvent) {
if (this.getInput('NUM').connection.targetBlock()) {
        this.setWarningText(null);
      } else {
        this.setWarningText('Must have an input block.');
      }
    });
  }
}
```
系统调用该函数，传递 change event。在函数内部，this是指block实例。
因为函数在任何更改中被调用，如果使用，开发人员应该确保监听器运行很快。还应该警惕可能级联或循环回到侦听器的工作区的更改（be wary of changes to the workspace that might cascade or loop back to the listener）。
有关示例，请参阅controls_flow_statements，logic_compare和procedures_ifreturnblock。
editable field具有自己的事件侦听器，用于输入验证以及产生其他影响.

### Mutator
允许高级块更改形状，特别是由于用户打开对话框来添加，删除或重新排列组件引起的。Mutators可以通过使用JSON的mutator键添加。
```javascript
//JSON
{
  // ...,
  "mutator":"if_else_mutator"
}
```

### Per-block configuration
块实例有许多属性来配置它们对用户的行为，这些可用于限制工作空间以反映域的某些属性（例如，恰好有一个“开始”事件），或者重点关注用户的effort（如tutorial）。

### Deletable State
默认情况下，用户可以删除可编辑工作区上的任何块（不是readOnly）。有时使某些块永久固定是有用的。例如，tutorial skeleton code。
```javascript
block.setDeletable(false);
```
任何块，包括标记为undeletable的块，都可以通过编程方式删除：
```javascript
block.dispose();
```
### Editable State
```javascript
block.setEditable(false);
```
当设置为false时，用户将无法更改块的字段（例如下拉列表和文本输入）。块可编辑的工作区中默认可编辑。


### Movable State
```javascript
block.setMovable(false);
```
当设置为false时，用户将无法直接移动块。作为另一个块的子块的不可移动块可能不会与该块断开连接，如果父项被移动，它将与其父节点一起移动。块在可编辑的工作空间上默认可移动。
在工作空间上的任何块（甚至不可移动的），可以编程使其移动。在JavaScript中，调用block.moveBy（dx，dy）。除非另有说明，工作区上的块的起始位置默认为（0,0）。

### Block data
```javascript
this.data = '16dcb3a4-bd39-11e4-8dfc-aa07a5b093db';
```
数据是附加到块的可选和任意字符串。当保存为XML时，数据字符串存储在<data> </ data>标签中，以便它可以往返回块。使用数据字符串将块与外部资源或任何其他自定义用途相关联。
如果块被duplicated或复制/粘贴，则数据字符串也被duplicated。Undeletable块不能duplicated或复制/粘贴。