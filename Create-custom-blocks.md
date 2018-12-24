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

![block_name](https://github.com/strawdiving/Blockly_demo/tree/master/ReadmeImages/block_name.png)

![block_name1](https://github.com/strawdiving/Blockly_demo/tree/master/ReadmeImages/block_name1.png)

您可以在先前保存的block之间进行切换，也可以通过单击库按钮(Block Library)创建新的空block。更改现有block的名称是快速创建具有类似定义的多个block的另一种方法。

![block_library](https://github.com/strawdiving/Blockly_demo/tree/master/ReadmeImages/block_library.png)

#### Exporting and importing a library
block将保存到浏览器的本地存储。清除浏览器的本地存储将删除您的block。要无限期地保存block，您必须下载库。您的block库被下载为可以导入的XML文件，以将Block Library设置为下载时的状态。
请注意，导入block库将替换当前block，因此您可能希望先导出。
导入和导出功能也是维护和共享不同组的自定义block的推荐方法。

![import_library](https://github.com/strawdiving/Blockly_demo/tree/master/ReadmeImages/import_library.png)

#### Block Exporter tab
一旦您设计了block，您将需要将block definitions and generator stubs导出，以在应用程序中使用它们。这是在Block Exporter tab上完成的。
存储在Block Library.中的每个block将显示在Block Selector中。单击block以选择或取消选择导出。如果要选择库中的所有block，请使用“Select” → “All Used In Workspace Factory”选项。

![block_selector](https://github.com/strawdiving/Blockly_demo/tree/master/ReadmeImages/block_selector.png)

导出设置允许您选择要定位的生成语言，以及对于所选block是否需要definitions, the generator stubs或both。选择这些后，点击“Export”下载您的文件。

![export_settings](https://github.com/strawdiving/Blockly_demo/tree/master/ReadmeImages/export_settings.png)
