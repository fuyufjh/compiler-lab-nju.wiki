## 功能实现

实现了必做和选做的所有功能。

`test`文件夹下，`sample1.cmm`~`sample10.cmm`是讲义中所有的测试样例，相应的后缀为`.output`的文件是它们对应的输出。

### 语法分析

抽象语法树是一个典型的多叉树数据结构，节点内存储了文法单元的类型、行号和值。

词法分析中，生成终结符的节点（`make_node_terminal()`）并作为`yylval`返回，注释和空格被忽略跳过；文法分析中，生成非终结符节点，并将生成式右边的节点连在当前节点下面（`add_children()`），自底向上构建AST，父节点的行号递归地取自子节点。

打印语法树即前序遍历ATS的过程。

### 错误处理和恢复

对于词法错误，在`lexical.l`中打印错误。

对于文法错误，用`%define parse.error verbose`产生详细信息，并用自定义的`yyerror()`打印。

错误恢复是通过包含`error`符号的产生式实现的，例如：`ExtDef -> error SEMI`，表示恐慌恢复时（此时栈顶为`error`）尝试移入`SEMI`；动作是调用`yyerrok`，表示可以恢复。

## 如何运行

```
$ cd compiler
$ make
$ ./parse code.cmm
```