# Create custom blocks
Blockly带有大量预定义的block。从数学函数到循环结构等。但是，为了与外部应用程序进行接口，必须创建自定义block以形成API，例如，创建绘图程序时，可能需要创建一个 “绘制半径为R的圆”的block。
在大多数情况下，最简单的方法是找到一个已经存在的类似的block，将其复制并根据需要进行修改。
## Blockly Developer Tools
一个基于Web的开发者工具，可以将部分Blockly配置过程自动化，包括创建自定义block，构建toolbox以及配置Web Blockly工作区。
流程由三部分组成：
- 使用Block Factory and Block Exporter（导出器）创建自定义block。
- 使用Workspace Factory构建toolbox和默认工作区。
- 使用Workspace Factory（当前是仅Web功能）配置工作区。
### Block Factory Tab
Block Factory tab帮助为自定义block创建 block definitions 和 code generators.
#### Managing the library
block由其名称引用，因此要创建的每个block必须具有唯一的名称。UI强制执行此操作并在您保存新block或“更新”现有block时强调。

![block_name](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/block_name.png)

![block_name1](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/block_name1.png)

您可以在先前保存的block之间进行切换，也可以通过单击库按钮(Block Library)创建新的空block。更改现有block的名称是快速创建具有类似定义的多个block的另一种方法。

![block_library](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/block_library.png)

#### Exporting and importing a library
block将保存到浏览器的本地存储。清除浏览器的本地存储将删除您的block。要无限期地保存block，您必须下载库。您的block库被下载为可以导入的XML文件，以将Block Library设置为下载时的状态。
请注意，导入block库将替换当前block，因此您可能希望先导出。
导入和导出功能也是维护和共享不同组的自定义block的推荐方法。

![import_library](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/import_library.png)

#### Block Exporter tab
一旦您设计了block，您将需要将block definitions and generator stubs导出，以在应用程序中使用它们。这是在Block Exporter tab上完成的。
存储在Block Library.中的每个block将显示在Block Selector中。单击block以选择或取消选择导出。如果要选择库中的所有block，请使用“Select” → “All Used In Workspace Factory”选项。

![block_selector](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/block_selector.png)

导出设置允许您选择要定位的生成语言，以及对于所选block是否需要definitions, the generator stubs或both。选择这些后，点击“Export”下载您的文件。

![export_settings](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/export_settings.png)

### Workspace Factory tab
Workspace Factory可以轻松配置工具箱和工作区中的默认blockset。您可以使用"Toolbox"和"Workspace"按钮在editing the toolbox和starting workspace之间进行切换。

![workspace_tab](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/workspace.png)

#### Building a toolbox
此选项卡可帮助构建工具箱的XML。The material 假设熟悉工具箱的功能。如果您已经在此处编辑了要编辑的工具箱的XML，则可以通过单击“Load to Edit”来加载它。
#### Toolbox without categories
如果您有几个block，并希望在没有任何类别的情况下显示它们，只需将它们拖入工作区，您将在预览中看到您的block出现在工具箱中。

![toolbox_without_categories](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/toolbox_without_categories.png)

#### Toolbox with categories
如果要按类别显示block，单击“+”按钮，然后在下拉项选择new category，这将添加一个类别到您的类别列表，您可以选择和编辑。
选择“Standard Category”以添加单个标准block类别（Logic, Loops, 等）或“Standard Toolbox”以添加所有标准block类别。使用箭头按钮重新排序类别。

![toolbox_with_categories](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/toolbox_with_categories.png)

要更改所选类别的名称或颜色，请使用“Edit Category”下拉菜单。将block拖动到工作区可以将block添加到所选类别里。

![edit_category](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/edit_category.png)

#### Advanced blocks
默认情况下，您可以将库中的任何标准block或任何block添加到工具箱。如果您在JSON中定义的block不在库中，可以使用“Import Custom Blocks”按钮导入。
一些block应该一起使用或包含默认值。这是通过groups and shadows完成的。在编辑器中连接的任何block将作为一个组添加到工具箱中。连接到另一个block的block也可以通过选择子block并单击“Make Shadow”按钮更改为阴影block。
注意：只有不包含变量的子block可以被更改为阴影block。
如果在其工具箱中包含variable或functionblock，请在工具箱中包含“Variables”或“Functions”类别，以允许用户充分利用该block。

#### Configuring a workspace (for web Blockly)
要配置工作区的不同部分，请转到“Workspace Factory”选项卡，然后选择“Workspace”。
#### Choose Workspace Options
为configuration options设置不同的值，并在预览区域中查看结果。启用网格或缩放可显示更多配置选项。此外，切换到using categories通常需要更复杂的工作空间;当您添加第一个类别时，会自动添加垃圾桶和滚动条。

![configure_options](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/configure_options.png)

#### Add Pre-loaded Blocks to the Workspace
这是可选的，但如果要在工作区中显示一个block集，可能需要：
- 当应用程序加载
- 当事件（advancing a level，单击帮助按钮等）被触发时。
将block拖入编辑空间，以便在预览中的工作空间中查看它们。您可以创建block组，禁用block，并在选择某些block时将它们变成阴影block。

![preload_blocks](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/preload_blocks.png)

#### Exporting
Workspace Factory为您提供以下导出选项：

![workspace_export](https://github.com/strawdiving/Blockly_demo/blob/master/ReadmeImages/workspace_export.png)

- Starter Code：产生starter html和javascript以注入您自定义的Blockly工作空间。
- 工具箱生成XML以specify your toolbox。
- Workspace Blocks 生成可以加载到工作区的XML。

