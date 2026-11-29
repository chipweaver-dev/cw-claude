# python_rules

## 代码风格

- 面向对象编程
  - 功能应该封装在类中
  - 类中定义 config dict ，初始化对象时传入
  - run 方法用于 main 调用

- 参数解析
  - argparse 解析参数
  - 选项如果需要指定则只包含两种形式 --argument1,-argument1, 禁止简写如 -a

- 文件管理
  - 如无特殊要求，默认通过 --output_dir, -output_dir 指定脚本运行过程所有输出文件路径
  - output_dir 默认值 f"<获取脚本名称>.out"

- log 系统
  - logging 库
  - 日志开头打印日期与实践，后续每条信息的时间戳只打印时间 hh:MM
  - 报错信息需要打印具体的 function 名称以及代码行数
  - 日志同时输出到 f"{output_dir}/<获取脚本名称>.log" 与 terminal

- 版本管理
  - 通过 __author__， __version__, __doc__ 全局变量进行版本管理与维护，方便ai工具迭代

## 命名 

- 遵循 PEP 8 命名规范
- 类名：PascalCase（大驼峰）
- 对象：snake_case（小写蛇形）
- 方法：snake_case（小写蛇形）, 动词开头，动宾结构
- 常量：SCREAMING_SNAKE_CASE(大写蛇形)
