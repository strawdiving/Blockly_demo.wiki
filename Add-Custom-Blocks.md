## Add Custom Blocks

描述块的外观和行为，包括文本，颜色，形状以及可以连接到的其他块。
大多数块可以使用Blockly Developer Tools进行定义，而不是手动创建下面的代码。
### Block definition

块由三个部分组成：

- Block definition对象：定义块的外观和行为，包括文本，颜色，字段和连接。
- Toolbox reference: 在工具箱XML中引用块类型，因此用户可以将其添加到workspace。
- Generator function: 生成此块的代码字符串。它一般用JavaScript编写，即使目标语言不是JavaScript，甚至是Blockly for Android。

web加载通过脚本文件加载块。blocks/文件夹包含了标准块的几个这样的示例。假设你的blocks不符合现有类别，请创建一个新的JavaScript文件。这个新的JavaScript文件需要包含在编辑器HTML文件中的<script ...>标签列表中。

典型的块定义如下所示:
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

JSON
```json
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
string_length这是块的类型名称。由于所有块共享相同的命名空间，因此使用由您的category组成的名称（在这种情况下是字符串），后跟块的function （在这种情况下为长度）是很好的。

这定义了以下块：!["string_length" block](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545617711904.png)

### Add Toolbox Reference

一旦定义好了block，使用type name来reference the block to the toolbox:
```xml
    <xml id="toolbox" style="display: none">
      <category name="Text">
        <block type="string_length"></block>
      </category>
      ...
    </xml>
```
### Add Generator Function

最后，要将块变换为代码，将block和一个generator函数配对。Generators特定于所需的输出语言，但标准的Generators通常采用以下格式：
```javascript
    Blockly.JavaScript['text_length'] = function(block) {
      // String or array length.
      var argument0 = Blockly.JavaScript.valueToCode(block, 'VALUE',
          Blockly.JavaScript.ORDER_FUNCTION_CALL) || '\'\'';
      return [argument0 + '.length', Blockly.JavaScript.ORDER_MEMBER];
    };
```
Generator导入block进行处理，它将输入（上面的VALUE输入）转换为代码字符串，然后将它们连接成更大的表达式。

### Toolbox

工具箱是用户可以拖动来创建新block的侧边栏菜单，使用XML来定义工具箱的结构，XML可能是节点树或字符串表达式。当XML注入页面时，该XML被传递给Blockly。如果不想手动输入XML，可以用Blockly Developer Tools构建一个toolbox，并使用可视化界面自动生成其toolbox XML。

这是一个最小的例子。

使用一个节点树:
```xml
    <xml id="toolbox" style="display: none">
      <block type="controls_if"></block>
      <block type="controls_whileUntil"></block>
    </xml>
    <script>
      var workspace = Blockly.inject('blocklyDiv',
          {toolbox: document.getElementById('toolbox')});
    </script>
```
使用字符串表示：
```html
    <script>
      var toolbox = '<xml>';
      toolbox += '  <block type="controls_if"></block>';
      toolbox += '  <block type="controls_whileUntil"></block>';
      toolbox += '</xml>';
      var workspace = Blockly.inject('blocklyDiv', {toolbox: toolbox});
    </script>
```
创建的toolbox如下：
![toolbox](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545618013477.png)
如果只是少量的blocks，那么它们可能没有任何category显示（如上面的最小例子）. 在这种简单模式下，所有可用的blocks都显示在工具箱中，workspace上没有滚动条，不需要垃圾桶。

#### Categories

工具箱中的blocks可以按categories组织，
```xml
    <xml id="toolbox" style="display: none">
      <category name="Control">
        <block type="controls_if"></block>
        <block type="controls_whileUntil"></block>
        <block type="controls_for">
      </category>
      <category name="Logic">
        <block type="logic_compare"></block>
        <block type="logic_operation"></block>
        <block type="logic_boolean"></block>
      </category>
    </xml>
```
![category](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545618099799.png)
类别的存在会改变Blockly的UI来支持更大的应用程序。有滚动条允许无限大的workspace，有垃圾桶，上下文菜单包含更多高级选项，例如添加注释或collapsing折叠 blocks。所有这些功能可以用配置选项 configuration options进行覆盖。

可以使用colour属性（optional）为每个category分配一个颜色,颜色是定义色调的数字（0-360）。
```xml
    <xml id="toolbox" style="display: none">
      <category name="Logic" colour="210">...</category>
      <category name="Loops" colour="120">...</category>
      <category name="Math" colour="230">...</category>
      <category name="Colour" colour="20">...</category>
      <category name="Variables" colour="330" custom="VARIABLE"></category>
      <category name="Functions" colour="290" custom="PROCEDURE"></category>
    </xml>
```
颜色用category左侧的小矩形显示，并将当前选定的category高亮显示为该颜色。

![catogory1](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545618158564.png)

#### Dynamic categories

有两类categories有特殊的行为，Variable和function categories没有内容定义，但是分别具有'VARIABLE'或'PROCEDURE'的'custom'属性。这些categories将使用相应的blocks自动填充。

还可以使用custom属性创建动态填充的弹出类别。例如，要使用自定义的一组颜色块创建弹出窗口：
```xml
    <category name="Colours" custom="COLOUR_PALETTE"></category>
```
定义回调函数提供category内容。此回调需要读入一个workspace并返回一个XML block元素的数组。
```javascript
     /**
     * Construct the blocks required by the flyout for the colours category.
     * @param {!Blockly.Workspace} workspace The workspace this flyout is for.
     * @return {!Array.<!Element>} Array of XML block elements.
     */
    myApplication.coloursFlyoutCallback = function(workspace) {
      // Returns an array of hex colours, e.g. ['#4286f4', '#ef0447']
      var colourList = myApplication.getPalette();
      var xmlList = [];
      if (Blockly.Blocks['colour_picker']) {
        for (var i = 0; i < colourList.length; i++) {
          var blockText = '<xml>' +
              '<block type="colour_picker">' +
              '<field name="COLOUR">' + colourList[i] + '</field>' +
              '</block>' +
              '</xml>';
          var block = Blockly.Xml.textToDom(blockText).firstChild;
          xmlList.push(block);
        }
      }
      return xmlList;
    };
```
在workspace上注册该callback
```javascript
    myWorkspace.registerToolboxCategoryCallback(
      'COLOUR_PALETTE', myApplication.coloursFlyoutCallback);
```
#### Tree of Categories

类别可以嵌套在其他类别中。
```xml
    <xml id="toolbox" style="display: none">
    <category name="Custom">
        <block type="start"></block>
        <category name="Move">
          <block type="move_forward"></block>
          <block type="move_backward"></block>
        </category>
        <category name="Turn">
          <block type="turn_left"></block>
          <block type="turn_right"></block>
        </category>
      </category>
    </xml>
```
一个category既可以包含sub-categories，也可以包含blocks。当Blockly被加载时，category默认显示为折叠的，但是可以使用<category name =“...”expanded =“true”>扩展category。

### Block Groups

XML可包含自定义blocks或groups of blocks。这里有四个blocks：

1. logic_boolean block:![logic_boolean](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545618619077.png)
2. math_number block，默认显示0 ![math_number](1545618632412](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545618632412.png)
3. controls_for block ，有3个 math_number blocks 和其连接 ![controls_for](1545618645005](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545618645005.png)
4. math_arithmetic block，有2个 math_number shadow blocks和其连接: ![math](1545618659814](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545618659814.png)

以下是在工具箱中生成这四个块的代码:
```xml
    <xml id="toolbox" style="display: none">
      <block type="logic_boolean"></block>
      <block type="math_number">
        <field name="NUM">42</field>
      </block>
      <block type="controls_for">
        <value name="FROM">
          <block type="math_number">
            <field name="NUM">1</field>
          </block>
        </value>
        <value name="TO">
          <block type="math_number">
            <field name="NUM">10</field>
          </block>
        </value>
        <value name="BY">
          <block type="math_number">
            <field name="NUM">1</field>
          </block>
        </value>
      </block>
      <block type="math_arithmetic">
        <field name="OP">ADD</field>
        <value name="A">
          <shadow type="math_number">
            <field name="NUM">1</field>
          </shadow>
        </value>
        <value name="B">
          <shadow type="math_number">
            <field name="NUM">1</field>
          </shadow>
        </value>
      </block>
    </xml>
```
这些自定义块或组的XML与Blockly的XML保存格式相同。为这些块构建XML的最简单的方法是使用Code application(即demos里的code example)来构建块，然后切换到XML选项卡并复制结果。x，y和id属性被工具箱忽略，可能被删除。

Shadow blocks是执行若干功能的占位符块：

They indicate the default values for their parent block. 指示其父blocks的默认值

- 允许用户直接键入值，而不需要fetch a number or string block
- 与常规块不同，如果用户在其上放置块，则它们将被替换
- 他们告知用户预期的值的类型。

Shadow blocks不能直接用Code application构建。相反，可以使用常规块，然后将XML中的<block ...>和</ block>更改为<shadow ...>和</ shadow>。

### Separators

在任何两个类别之间添加</span>标签将创建一个分隔符。
![separator](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545618771431.png)
默认情况下，每个块与其下邻居分开24个像素。这种分离可以使用'gap'属性改变，这将取代默认的差距。
```xml
    <xml id="toolbox" style="display: none">
      <block type="math_number"></block>
      <sep gap="32"></sep>
      <block type="math_arithmetic">
        <field name="OP">ADD</field>
      </block>
      <sep gap="8"></sep>
      <block type="math_arithmetic">
        <field name="OP">MINUS</field>
      </block>
    </xml>
```
调整块之间的间隙允许在工具箱中创建块的逻辑组。

### Buttons and Labels

可以将按钮或标签放在工具箱中的任何位置。
```xml
    <xml id="toolbox" style="display: none">
      <block type="logic_operation"></block>
      <label text="A label" web-class="myLabelStyle"></label>
      <label text="Another label"></label>
      <block type="logic_negate"></block>
      <button text="A button" callbackKey="myFirstButtonPressed"></button>
      <block type="logic_boolean"></block>
    </xml>
    <style>
    .myLabelStyle>.blocklyFlyoutLabelText {
      font-style: italic;
      fill: green;
    }
    </style>
```
![buttons](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545619016919.png)
您可以指定一个CSS类名称以应用于您的按钮或标签。在上述示例中，第一个标签使用自定义样式，而第二个标签使用默认样式。

按钮应该有回调函数;标签不应该。要为给定按钮设置回调点击，请使用
```javascript
    yourWorkspace.registerButtonCallback(yourCallbackKey,yourFunction)
```
函数应该接受点击的按钮作为参数。变量类别中的“Create variable...”按钮是具有回调的按钮的一个很好的例子。

### Disabled

工具箱中的块可以使用可选的disabled属性单独禁用：
```xml
    <xml id="toolbox" style="display: none">
      <block type="math_number"></block>
      <block type="math_arithmetic"></block>
      <block type="math_single" disabled="true"></block>
    </xml>
```
可以使用禁用块来限制用户的选择。某些achivements可能会解锁高级块。
![disabled](C:\Users\wurenji.ZKXS\AppData\Roaming\Typora\typora-user-images\1545619114277.png)

### Changing the Toolbox

应用程序可以随时使用单个函数调用更改工具箱中可用的块：
```javascript
    workspace.updateToolbox(newTree);
```
如初始配置中的情况，newTree可以是节点树或字符串表示。唯一的限制是模式不能改变;

如果在初始定义的工具箱中有类别，那么新的工具箱也必须有类别（尽管类别可能会改变）。同样，如果初始定义的工具箱没有任何类别，则新工具箱可能没有任何类别。

请注意，此时更新工具栏会导致一些小的UI复位：

- 在具有类别的工具箱中，如果打开了弹出窗口，则弹出窗口将关闭。
- 在没有类别的工具箱中，用户更改的任何字段fields（如下拉列表）将恢复为默认值。
- 任何工具箱很长时间超出了页面，它的滚动条将跳回到顶部。
