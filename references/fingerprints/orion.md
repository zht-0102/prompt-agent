# 工程指纹：Orion / SWS 老旧单体

## 匹配特征
- 存在 `shrj/` 或 `gxgs/` 目录
- `lib/` 下大量 jar 包，根目录无 Maven / Gradle 构建文件

## 默认假设与佐证方法
以下红线均为**默认假设**，注入最终 Prompt 前逐项佐证；无法佐证时在该条款后标注"（基于指纹推断，待确认）"。

| 默认假设 | 佐证方法 |
| :--- | :--- |
| 源码全为 GB2312 编码 | 用 `file --mime-encoding` 抽查 1~2 个含中文的源文件；输出为 `iso-8859-1` / `unknown-8bit` 且中文内容正常即确认（`file` 常将 GB2312 识别为这两种） |
| 运行环境 JDK 1.6 | 查 `build.xml` 的 `source` / `target` 属性；或抽查现存代码确认无 Lambda / Stream / 菱形语法 |
| EJB + JSP 体系 | 抽查 `ejb-jar.xml`、EJB 注解或 JSP 目录结构 |
| 测试用 JUnit 3.8 | 抽查测试类是否 `extends TestCase` |

## 红线（注入最终 Prompt）
- 🚨 **编码守护**：全工程源码文件（`.java`, `.js`, `.jsp`, `.html`, `.properties`）保持 GB2312 编码。严禁直接以 UTF-8 覆盖写入导致中文损坏为乱码（U+FFFD），修改须采用字节安全方式。
- 🚨 **JDK 1.6 语法禁忌**：禁止 Lambda（`->`）、Stream API、泛型菱形操作符（`new ArrayList<>()` 必须写全类型参数）；匿名内部类引用的局部变量必须显式声明 `final`。
- 🚨 **公共框架**：`lib/sws_framework_new/` 为公共框架，禁止修改公共基类签名；确需修改时必须声明回归范围。

## 探查目录映射
| 方向 | 位置 |
| :--- | :--- |
| 后端 | `lib/sws_ierp_<模块>_new/src/com/shrj/ierp/<模块>/` |
| 前端 | `shrj/ierp/cn/subsys/<模块>/` |
| 数据层 | `sws_ierp_model/`、`lib/**/META-INF/` |
| 公共框架 | `lib/sws_framework_new/` |

## 交付备注
- 编译产物输出到 `classes/`；验证使用 JUnit 3.8 运行方式。
- 修改后用 `file --mime-encoding` 验证编码仍为 `iso-8859-1` / `unknown-8bit`，并抽查中文内容无乱码。
