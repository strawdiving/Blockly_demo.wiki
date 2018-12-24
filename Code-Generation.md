## Code Generators

Blockly的大多数应用程序都要求将用户程序翻译成JavaScript，Python，PHP，Lua，Dart或其他语言。此操作在客户端由Blockly执行。

### Generating Code

第一步是包含有关语言的generator。包含以下generator：

- javascript_compressed.js
- python_compressed.js
- php_compressed.js
- lua_compressed.js
- dart_compressed.js

generator类应该包含在blockly_compressed.js之后。例如，
```html
    <script src="blockly_compressed.js"></script>
    <script src="javascript_compressed.js"></script>
```
可以随时从应用程序里通过此调用将用户的block导出到代码：
```javascript
    var code = Blockly.JavaScript.workspaceToCode(workspace);
```
用Python，PHP，Lua或Dart替换JavaScript，以切换生成的语言。

### Realtime Generation

生成代码是一个非常快速的操作，所以经常调用这个函数没有任何的危害。一个常见的策略是为Blockly的change事件添加一个事件监听器来实时生成和显示代码：
```javascript
    function myUpdateFunction(event) {
      var code = Blockly.JavaScript.workspaceToCode(workspace);
      document.getElementById('textarea').value = code;
    }
    workspace.addChangeListener(myUpdateFunction);
```
## Events

workspace上的每个更改都会触发一个事件。这些事件充分描述了每个变化的前后状态。

### Listening to Events

workspaces具有可用于侦听事件流的addChangeListener和removeChangeListener方法.

一个例子是实时生成代码。另一个例子是demos/maxBlocks。通常情况下，这两个例子都不关心触发事件是什么。他们只关心workspace的当前状态。

更复杂的事件侦听器将查看触发事件。以下示例检测用户何时创建第一个评论，发出警报，然后停止监听则不会再触发其他警报。
```javascript
    function onFirstComment(event) {
      if (event.type == Blockly.Events.CHANGE &&
          event.element == 'comment' &&
          !event.oldValue && event.newValue) {
        alert('Congratulations on creating your first comment!')
        workspace.removeChangeListener(onFirstComment);
      }
    }
    workspace.addChangeListener(onFirstComment);
```
block还有另一种监听事件流的方法。一个block可以定义一个onchange函数，当block的workspace发生变化时，它将被调用。

### Event Types

所有事件都有以下常见属性。

| Name        | Type   | Description                                                  |
| ----------- | ------ | ------------------------------------------------------------ |
| type        | string | Blockly.Events.CREATE, Blockly.Events.DELETE, Blockly.Events.CHANGE, Blockly.Events.MOVE, Blockly.Events.UI之一, |
| workspaceId | string | UUID of workspace. workspace可以通过Blockly.Workspace.getById(event.workspaceId)获取 |
| blockId     | string | UUID of block. block可以通过workspace.getBlockById(event.blockId)获取 |
| group       | string | UUID of group. 一些事件是组的不可分割的的一部分, 如inserting a statement in a stack. |  

#### Blockly.Events.CREATE

Create 事件有两个额外的属性。

 | Name | Type   | Description                                                  |
| ---- | ------ | ------------------------------------------------------------ |
| xml  | object | 定义新块及其连接着的子块的XML树 |
| ids  | array  | 包含新块及其连接着的子块的UUID的数组 |

#### Blockly.Events.DELETE

Delete 事件有两个额外的属性。

 | Name   | Type   | Description                                                  |
| ------ | ------ | ------------------------------------------------------------ |
| oldXml | object | 定义要删除的块及其连接着的子块的XML树 |
| ids    | array  | 包含要删除的块及其连接着的子块的UUID的数组 |

#### Blockly.Events.CHANGE

Change 事件有4个额外的属性。

| Name     | Type   | Description                                                  |
| -------- | ------ | ------------------------------------------------------------ |
| element  | string | 'field', 'comment', 'collapsed', 'disabled', 'inline', 'mutate'之一 |
| name     | string | 如果是字段的更改，则为该字段的名称 |
| oldValue | value  | 原始值                                              |
| newValue | value  | 更改值                                              |               

#### Blockly.Events.MOVE

Move 事件有6个额外的属性。

 | Name          | Type   | Description                                                  |
| ------------- | ------ | ------------------------------------------------------------ |
| oldParentId   | string | 旧的父block的UUID，如果是顶级块，则为Undefined |
| oldInputName  | string | 旧的父block的输入名称，如果它是顶级块或父级的下一个块，则为Undefined |
| oldCoordinate | object | 如果是顶级block，则是其X和Y坐标。如果它有一个父block，则为Undefined |
| newParentId   | string | 新的父block的UUID，如果是顶级块，则为Undefined |
| newInputName  | string | 新的父block的输入名称，如果它是顶级块或父级的下一个块，则为Undefined |
| newCoordinate | object | 如果是顶级block，则是其X和Y坐标。如果它有一个父block，则为Undefined |

#### Blockly.Events.UI

UI事件有3个额外的属性。

| Name     | Type   | Description                                                  |
| -------- | ------ | ------------------------------------------------------------ |
| element  | string | 'selected', 'category', 'click', 'commentOpen', 'mutatorOpen', 'warningOpen'之一 |
| oldValue | value  | 原始值                                              |
| newValue | value  | 更改值                                               |                      

UI事件表示的UI动作列表将变得更全面，如滚动，缩放，拖动气泡等。demos/mirror即两个Blockly实例使用事件在它们之间进行同步的例子。

## Grid

Blockly的主要workspace可以选择有一个grid。可以将blocks卡入网格，实现更整洁的布局。这对大型应用程序中多个code groupings分布在大面积上的情况特别有用。

网格的设置用一个对象定义，该对象是Blockly的配置的一部分。这是一个例子：
```javascript
    var workspace = Blockly.inject('blocklyDiv',
        {toolbox: document.getElementById('toolbox'),
         grid:
             {spacing: 20,
              length: 3,
              colour: '#ccc',
              snap: true},
         trashcan: true});
```
### Spacing

最重要的网格属性是定义网格点之间距离的间距。默认值为0，即无网格。以下是间隔设置为10,20和40的示例：

![spacing](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/spacing.png)

### Length

length属性是定义网格点形状的数字。长度为0会导致一个不可见的网格（但仍然可以被捕捉到），长度为1（默认值）是dots，较长的长度是crosses，长度等于或大于spacing则变成graph paper。以下是长度设置为1,5和20的示例：

![length](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/length.png)

### Colour

color属性是一个设置点颜色的字符串。注意英国的拼写。使用任何CSS兼容格式，包括＃f00，＃ff0000或rgb（255，0，0）。默认值为＃888。以下是颜色设置为＃000，#ccc和＃f00的示例：

![colour](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/colour.png)

### Snap

snap属性是布尔值，用于设置block放置在workspace上时是否应捕捉到最近的网格点。默认值为false。

### Zoom

Blockly的主要workspace可以由用户动态地进行扩展，也可以由开发者静态地扩展。

zoom设置用一个对象定义，该对象是作为Blockly的配置的一部分。

example:
```javascript
    var workspace = Blockly.inject('blocklyDiv',
        {toolbox: document.getElementById('toolbox'),
         zoom:
             {controls: true,
              wheel: true,
              startScale: 1.0,
              maxScale: 3,
              minScale: 0.3,
              scaleSpeed: 1.2},
         trashcan: true});
```
### controls

设置为true可显示缩放中心，放大和缩小按钮。默认为false。

![controls](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/controls.png)

### wheel

设置为true允许鼠标滚轮放大。默认为false。

### startScale

初始放大倍数。对于具有多个级别的应用程序，startScale通常在first level设置为较高的值，在随后的level变得更加复杂时逐渐降低。默认为1.0。

### maxScale

最大倍数，默认为3。

### minScale

最小倍数，默认为0.3。

### scaleSpeed

对于每个zooming in-out步骤， scale被乘以或者除以 ，这意味着：scale = scaleSpeed ^ steps。在此公式中，zoom-out的steps是减少的， subtracted and zoom-in的steps是增加的。默认为1.2。
