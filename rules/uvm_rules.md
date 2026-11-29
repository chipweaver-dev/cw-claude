# UVM 编码规则

适用于所有项目中的 UVM component / object。

## 1. 统一日志 ID：tID 成员

每个 UVM class 必须声明一个 `string tID;` 成员，并在 `new()` 中赋值为 `get_type_name()`；所有 UVM 日志宏（`` `uvm_info `` / `` `uvm_warning `` / `` `uvm_error `` / `` `uvm_fatal ``）的 ID 参数一律传 `tID`，禁止使用硬编码字符串字面量。

```systemverilog
class phy_proc extends uvm_component;

    `uvm_component_utils(phy_proc)
    string tID;

    function new(string name, uvm_component parent);
        super.new(name, parent);
        tID = get_type_name();
    endfunction

    task some_task();
        `uvm_info(tID, "message", UVM_LOW)
        `uvm_fatal(tID, "fatal message")
    endtask

endclass
```

- `uvm_object`（sequence / transaction / config 对象等）同理：`function new(string name = "");` 中赋 `tID = get_type_name();`。
- 类外实现（out-of-line，如 `task phy_proc::phy_init(...)`）的方法内同样使用 `tID`，类方法可直接访问该成员。

**Why:** 用类名做统一 ID，避免硬编码（如 `"PHY_PROC"`）；类重命名时日志 ID 自动同步，跨组件风格一致。
