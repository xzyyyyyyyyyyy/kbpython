# hubu-timetable-exporter

湖北大学教务系统课表批量导出工具：自动采集各院系、年级、专业、班级的课表参数，一键把课表导出为 Excel。

> 状态：可用（v1.0）。依赖教务系统现有页面结构，页面改版后可能需要调整脚本。

## 功能

- **单个导出**：按提示依次选择院系、年级、专业、班级、学期、校区，导出一个班的课表。
- **批量导出**：读取筛选好的参数表，逐个班级导出，按「专业 / 年级」自动分文件夹归档，失败的班级记录到 `采集失败列表.csv`。
- **参数采集**：遍历「理论课表 - 各类课表查询」页面下的全部组合，生成 `所有的课表参数.csv`。
- **参数筛选**：按年级等条件筛出需要的班级（默认保留 2022–2025 级）。
- **菜单式 exe**：打包成单个 `timetable_menu.exe`，没有 Python 环境也能用。

## 快速开始

### 直接使用（推荐）

1. 到 [Releases](https://github.com/xzyyyyyyyyyyy/hubu-timetable-exporter/releases/latest) 下载压缩包并解压，里面有 `timetable_menu.exe` 和 `筛选的课表参数.csv`。
2. 双击 `timetable_menu.exe`，选择 `3`（单个导出）或 `4`（批量导出）。
3. 按提示在 Chrome 中登录教务系统，复制 Cookie 里的 `JSESSIONID` 粘贴进来。
4. 导出的文件在 `全部课表导出/` 下。

菜单中的 `1`、`2` 用于重新采集和筛选参数，一般用户不需要。

### 从源码运行

需要 Python 3.8+、Chrome 和对应版本的 chromedriver。

```bash
pip install -r requirements.txt
python 菜单启动.py
```

各功能也可以单独运行：

| 脚本 | 作用 | 输出 |
| --- | --- | --- |
| `采集参数.py` | 采集全部课表参数 | `所有的课表参数.csv` |
| `筛选课表参数.py` | 按年级筛选（改 `target_years`） | `筛选的课表参数.csv` |
| `选择采集课表.py` | 交互式导出单个班级 | Excel |
| `批量采集课表.py` | 按参数表批量导出 | `全部课表导出/专业/年级/*.xlsx` |

### 打包 exe

```powershell
python -m pip install pyinstaller
.\build_exe.ps1
# 输出：dist/timetable_menu.exe
```

exe 会在当前目录、exe 所在目录和上一级目录中查找 CSV 参数文件。

## 项目结构

```
菜单启动.py / run_menu.py   菜单入口（exe 的入口）
采集参数.py                 参数采集
筛选课表参数.py             参数筛选
选择采集课表.py             单个班级导出
批量采集课表.py             批量导出与归档
app_paths.py                exe 与源码两种运行方式下的路径处理
build_exe.ps1               PyInstaller 打包脚本
sample_kb.html              课表页面样例，用于调试解析
```

## 常见问题

- **JSESSIONID 失效**：重新登录教务系统，复制最新的值。每次运行都需要重新输入，程序不保存。
- **采集失败或没有数据**：检查参数是否正确、网络是否通畅，或稍后重试；建议先用少量班级试跑。
- **CSV 读取报错**：确认文件是 UTF-8 编码，列顺序与脚本一致。
- **Windows Defender 拦截 exe**：选择「仍要运行」。

## 使用须知

只用自己的账号访问自己有权限查看的数据，批量导出时注意控制频率，不要给教务系统造成压力。

## 许可证

[MIT](LICENSE)
