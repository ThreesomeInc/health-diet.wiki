# 食材表以及食材赋值表导入方式

食材表以及食材赋值表使用工具 `ExcelImporter` 进行数据导入，执行程序后将会在当前路径下生成`food_tbl.csv`,`food_weight_tbl.csv`两份csv文件，分别对应数据库中的`food_tbl`食材表与`food_weight_tbl`食材赋值表。

导入步骤
* 修改`ExcelImporter`中的`filePath`指向食材表excel文件
* 修改`totalRows`指定要导入的数据行数，因为有脏格式问题，所以一定要指定行数
* 执行程序
* 将生成的csv使用数据库工具导入数据库

# 菜谱表和菜谱赋值表导入方式

菜谱表以及菜谱赋值表使用工具 `RecipeImporter` 进行数据导入，执行程序后将会在当前路径下生成`recipe_tbl.csv`,`recipe_weight_tbl.csv`两份csv文件，分别对应数据库中的`recipe_tbl`菜谱表与`recipe_weight_tbl`菜谱赋值表。

导入步骤
* 修改`ExcelImporter`中的`filePath`指向菜谱表excel文件
* 修改`totalRows`指定要导入的数据行数，因为有脏格式问题，所以一定要指定行数
* 执行程序
* 将生成的csv使用数据库工具导入数据库

# 常见问题
1. 报FileNotFoundException，请检查文件路径。
2. 不能生成指定的csv文件请根据异常内容检测数据是不是有问题，如出现了符号等无法转化为数据的东西。
3. 生成的csv文件不能导入数据库，请检测csv文件与数据库中的表字段是否一一对应，如有变化请按照需要修改。