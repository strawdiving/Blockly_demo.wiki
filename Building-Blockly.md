## Building Blockly

Blockly由超过一百个JavaScript文件组成。通过互联网加载这些对最终用户来说是缓慢的体验。为了使Blockly加载速度更快，它可以压缩到总共大约150kb的文件。

Blockly带有源代码和压缩文件，除非你正在hacking in core, blocks, generators, 或者msg 文件夹，否则不需要构建Blockly。

压缩Blockly非常简单。假设您安装了Python 2.x，只需在Blockly的根目录中运行build.py即可：python build.py

此命令大约需要20秒钟，使用Google的在线Closure Compiler rebuild几个关键文件：

- core/ 目录的内容和closure-library/的 相关的bits 变成blockly_compressed.js.
- 生成一个名为blockly_uncompressed.js的替代文件（见下文）。
- blocks/ 目录的内容变成 blocks_compressed.js.
- generators/目录的内容变成javascript_compressed.js， python_compressed.js， php_compressed.js和dart_compressed.js.
- 对messages.js文件的任何更改都映射到msg / json文件上，之后重新生成msg / js文件。

### Compressed Mode

作为压缩的结果，Blockly可以通过少量的HTTP请求加载：
```html
    <script src="blockly_compressed.js"></script>
    <script src="blocks_compressed.js"></script>
    <script src="javascript_compressed.js"></script>
    <script src="msg/js/en.js"></script>
```
### Uncompressed Mode

开发Blockly时，请使用未压缩模式。让我们分开上面列出的四个脚本，找到它们的未压缩版本：

### Core
```html
    <script src="blockly_compressed.js"></script>
    <script src="blockly_uncompressed.js"></script>
```
blockly_uncompressed.js文件由构建脚本生成，并加载所有必需的core /和closure-library /文件。

### Blocks
```html
    <script src="blocks_compressed.js"></script>
```
 If one is hacking the default blocks, 使用原始源文件替换压缩块文件:
```html
    <script src="blocks/logic.js"></script>
    <script src="blocks/loops.js"></script>
    <script src="blocks/math.js"></script>
    <script src="blocks/text.js"></script>
    <script src="blocks/lists.js"></script>
    <script src="blocks/colour.js"></script>
    <script src="blocks/variables.js"></script>
    <script src="blocks/procedures.js"></script>
```
### Generators
```html
    <script src="javascript_compressed.js"></script>
```
如果hacking in default blocks，使用原始源文件替换压缩块文件（根据需要将“javascript”更改为“python”，“php”，“lua”或“dart”）
```html
    <script src="generators/javascript.js"></script>
    <script src="generators/javascript/logic.js"></script>
    <script src="generators/javascript/loops.js"></script>
    <script src="generators/javascript/math.js"></script>
    <script src="generators/javascript/text.js"></script>
    <script src="generators/javascript/lists.js"></script>
    <script src="generators/javascript/colour.js"></script>
    <script src="generators/javascript/variables.js"></script>
    <script src="generators/javascript/procedures.js"></script>
```
### Language
```html
    <script src="msg/js/en.js"></script>
```
用messages.js更换语言文件（en, ru, vi, etc）：
```html
    <script src="msg/messages.js"></script>
```
### Playground

hacking in Blockly's core时，playground是非常有用的工具。只需浏览器打开tests / playground.html。

特性：

- 所有的代码都未压缩，以便快速开发。
- 所有默认块（除了一些不推荐的块）。
- 所有语言生成器（JavaScript，Python，PHP，Lua和Dart）。
- 导入和导出程序为XML。
- 在LTR和RTL布局之间切换。
- 在工具箱布局之间切换。
- 渲染器的压力测试。
- 记录控制台中的所有事件。

在Google，几乎所有的Blockly的开发都是使用playground。builds仅在发布新版本之前完成。

## 将Blockly注入Web

Blockly for web 通过脚本文件加载块，blocks/文件夹包含几个这样的例子（for standard blocks）。假设你的blocks不符合现有category，需要创建一个新的JavaScript文件。这个新的JavaScript文件需要包含在编辑器HTML文件中的<script ...>标签列表中。

将Blockly放入网页的最简单方法是将其放入空的“div”标签。

### Injection

首先，包括核心Blockly脚本和核心block集, 请注意，路径可能会有所不同，具体取决于您的页面的什么位置与Blockly相关：
```html
    <script src="blockly_compressed.js"></script>
    <script src="blocks_compressed.js"></script>
```
然后包括用户语言的消息（在这种情况下是英文）：
```html
    <script src="msg/js/en.js"></script>
```
在页面body块中的某个位置添加空的div，并设置其大小：
```html
    <div id="blocklyDiv" style="height: 480px; width: 600px;"></div>
```
在页面上的任何位置添加工具箱的结构
```xml
    <xml id="toolbox" style="display: none">
      <block type="controls_if"></block>
      <block type="controls_repeat_ext"></block>
      <block type="logic_compare"></block>
      <block type="math_number"></block>
      <block type="math_arithmetic"></block>
      <block type="text"></block>
      <block type="text_print"></block>
    </xml>
```
最后，调用以下方法将Blockly注入一个空的div。该脚本应位于页面底部，或由onload事件调用。
```html
    <script>
      var workspace = Blockly.inject('blocklyDiv',
          {toolbox: document.getElementById('toolbox')});
    </script>
```
workspace变量当前未被使用，但是在保存blocks或生成代码时有用，如果将多个Blockly实例注入到同一页面上，请确保每个返回的workspace都存储在不同的变量中。

### Resize Workspace

如果要调整blocks大小以填充屏幕上的可用空间，而不是固定大小。有几种方法可以实现，包括使用iframe，CSS和JavaScript定位。本页展示了一种强大而灵活的叠加方式。本页展示了一种强大而灵活的叠加方式。

分为三步：1）定义区域，2）注入Blockly，3）将Blockly放在这个区域。

1. 定义区域

使用HTML表格或div和CSS，创建一个空白区域，该区域会随着页面调整大小而重新排列。确保该区域有一个ID（这里我们称为blocklyArea）。

2. Injection

注入过程同上文Injection。添加scripts, blocklyDiv 元素, toolbox, 以及injection script. Blockly现在应该能在页面上运行，但不在应该的位置上（可能在屏幕外）。

3. Positioning

最后一步是将blocklyDiv元素放在blocklyArea元素上，从blocklyDiv中删除高度和宽度样式，添加绝对定位：
```html
    <div id="blocklyDiv" style="position: absolute"></div>
```
然后用包含“blocklyDiv”替换“blocklyArea”的注入脚本替换原先的脚本：
```html
    <script>
      var blocklyArea = document.getElementById('blocklyArea');
      var blocklyDiv = document.getElementById('blocklyDiv');
      var workspace = Blockly.inject(blocklyDiv,
          {toolbox: document.getElementById('toolbox')});
      var onresize = function(e) {
        // Compute the absolute coordinates and dimensions of blocklyArea.
        var element = blocklyArea;
        var x = 0;
        var y = 0;
        do {
          x += element.offsetLeft;
          y += element.offsetTop;
          element = element.offsetParent;
        } while (element);
        // Position blocklyDiv over blocklyArea.
        blocklyDiv.style.left = x + 'px';
        blocklyDiv.style.top = y + 'px';
        blocklyDiv.style.width = blocklyArea.offsetWidth + 'px';
        blocklyDiv.style.height = blocklyArea.offsetHeight + 'px';
      };
      window.addEventListener('resize', onresize, false);
      onresize();
      Blockly.svgResize(workspace);
    </script>
```

