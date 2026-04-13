[README(jepguard).txt](https://github.com/user-attachments/files/26675662/README.jepguard.txt)
JEP Guard Python Extension with Test Runner

简介

这是 JEP Guard 的 Python 扩展版，实现了插件核心功能并附带自动化 Test Runner，用于测试功能是否正常。

功能包括：

* 高风险命令拦截（如 rm, mv, cp）
* 用户确认机制（CLI，可选 GUI）
* 执行 / 阻止命令
* 审计日志记录和 JSON 导出
* 可选生成 JEP 收据
* 自动化测试 Test Runner，支持批量命令、日志验证、收据验证

文件结构

jep-guard-python/
├── jep_guard.py          # 扩展版核心代码
├── test_runner.py        # 自动化测试运行器
├── README.txt            # 使用说明
├── jep_guard_audit.log   # 日志文件（运行后生成）
└── jep_guard_audit.json  # JSON日志导出（运行后生成）

安装与依赖

1. 安装 Python 3.x
2. 安装 tkinter（可选，用于 GUI 确认弹窗）：
   pip install tk
3. 可选：JEP 收据生成需安装 SDK（模拟版可跳过）
   npm install -g @jep-eth/sdk

使用方法

运行核心扩展：
python jep_guard.py

* 输入命令进行测试
* 高风险命令（rm, mv, cp）会提示确认
* 输入 export 可导出日志 JSON
* 输入 exit 退出程序

使用 GUI 确认：
修改 main(use_gui=True) 来启用 GUI

配置收据生成：
CONFIG["use_jep_receipt"] = True

运行 Test Runner：
python test_runner.py

* 支持模拟用户确认（允许/阻止）
* 验证日志记录和 JSON 导出
* 验证 JEP 收据生成（可选）
* 输出批量测试报告

扩展与改写

* 可以自定义高风险命令列表
* 可替换 CLI 确认为 GUI 界面
* 日志策略可改写
* JEP 收据生成可去掉或替换为自定义验证
