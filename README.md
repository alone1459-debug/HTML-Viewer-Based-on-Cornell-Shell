来源提供 `coldsofttech/cornea-shell` 。项目地址：<https://github.com/coldsofttech/CorneaShell>

根据自己的要求让大肥鱼编写打包生成的，利用msedgewebview2打开html文件，根据需求取消地址栏，取消弹窗，取消网络访问

下面是大肥鱼答复生成的步骤及代码

直接双击无窗口，文件选择软件打开才出现窗口
# ️ Cornea Viewer

一个基于 `coldsofttech/cornea-shell` 的轻量级本地 HTML 查看器。支持将 HTML 文件或文件夹直接拖拽到打包好的 `.exe` 文件上，即可在安全的独立窗口中预览，并自动拦截外部网络请求。

## ️ 整体打包架构

新的流程非常简单，只分两步：

1. **编写一个 Python 启动脚本**：内部使用 `cornea` 的 Python API（`Shell`、`Static`、`Window`）来创建窗口和本地服务。
2. **用 PyInstaller 打包**：将这个脚本以及 `cornea` 库的所有依赖打包成单个 `.exe` 文件。

---

##  第一步：编写 Python 启动脚本（`launcher.py`）

这个脚本是新的核心，负责接收拖拽的 HTML 文件路径、处理资源复制、注入安全脚本，并最终调用 `cornea-shell` 启动窗口。

```python
import sys
import os
import shutil
import tempfile
import json
from pathlib import Path
from cornea import Shell, Static, Window

# --- 注入的网络安全脚本 (与之前 C# 版本一致) ---
NET_GUARD_HTML = """
<meta http-equiv="Content-Security-Policy" content="default-src 'self' 'unsafe-inline' 'unsafe-eval' data: blob:; connect-src 'self'; form-action 'self'; frame-src 'self'; object-src 'none';">
<script>
(function(){
  function blockExt(u){
    try {
      var url = new URL(u, location.href);
      if (url.origin !== location.origin) {
        console.warn('[Cornea] Blocked external network:', url.href);
        return true;
      }
    } catch(e){}
    return false;
  }
  document.addEventListener('click', function(e){
    var el = e.target;
    while(el && el !== document){
      if(el.tagName === 'A' && el.href){
        if(blockExt(el.href)){ e.preventDefault(); e.stopPropagation(); }
        return;
      }
      el = el.parentNode;
    }
  }, true);
  document.addEventListener('submit', function(e){
    var f = e.target;
    if(f && f.action && blockExt(f.action)){ e.preventDefault(); e.stopPropagation(); }
  }, true);
  var _open = window.open;
  window.open = function(u){ if(u && blockExt(u)) return null; return _open.apply(window, arguments); };
  if(window.navigation && window.navigation.addEventListener){
    window.navigation.addEventListener('navigate', function(e){
      var u = e.destination && e.destination.url;
      if(u && blockExt(u)){ e.preventDefault(); }
    });
  }
})();
</script>
"""

def copy_bundle(target_path):
    """将拖入的文件或文件夹复制到临时目录，并注入安全脚本"""
    temp_dir = Path(tempfile.mkdtemp(prefix="cornea_bundle_"))
    target = Path(target_path)

    if target.is_dir():
        shutil.copytree(target, temp_dir, dirs_exist_ok=True)
        index_html = temp_dir / "index.html"
        if not index_html.exists():
            # 如果没有 index.html，查找第一个 .html/.htm 文件并重命名
            for f in temp_dir.glob("*.htm*"):
                f.rename(index_html)
                break
        if index_html.exists():
            inject_net_guard(index_html)
    elif target.is_file():
        src_dir = target.parent
        base_name = target.stem
        index_html = temp_dir / "index.html"
        shutil.copy2(target, index_html)

        # 复制关联的 _files 文件夹和静态资源 (CSS/JS/图片等)
        for suffix in ["_files", ".files"]:
            d = src_dir / f"{base_name}{suffix}"
            if d.is_dir():
                shutil.copytree(d, temp_dir / f"{base_name}{suffix}", dirs_exist_ok=True)

        # 复制同目录下的静态资源文件和文件夹
        for ext in [".css", ".js", ".json", ".png", ".jpg", ".gif", ".svg", ".woff", ".woff2"]:
            for f in src_dir.glob(f"*{ext}"):
                shutil.copy2(f, temp_dir / f.name)
        for sub in ["assets", "css", "js", "images", "img", "fonts", "static", "media"]:
            d = src_dir / sub
            if d.is_dir():
                shutil.copytree(d, temp_dir / sub, dirs_exist_ok=True)

        inject_net_guard(index_html)
    return temp_dir

def inject_net_guard(html_path):
    """向 HTML 文件注入安全脚本，避免重复注入"""
    data = html_path.read_bytes()
    if b"CorneaNetGuard" in data:
        return
    inject = (NET_GUARD_HTML + "\r\n").encode("ascii")
    # 在 <head> 或 <body> 标签后插入
    for tag in [b"<head", b"<body"]:
        idx = data.lower().find(tag)
        if idx != -1:
            pos = data.find(b">", idx) + 1
            data = data[:pos] + inject + data[pos:]
            break
    else:
        data = inject + data
    html_path.write_bytes(data)

def main():
    if len(sys.argv) < 2:
        print("请将 HTML 文件或文件夹拖到此程序上。")
        sys.exit(1)

    target_path = sys.argv[1]
    temp_dir = copy_bundle(target_path)

    # 使用 cornea-shell 的 Python API 启动窗口
    shell = Shell(
        Static(str(temp_dir)),
        window=Window(
            title="Cornea Viewer",
            width=1280,
            height=800,
            frameless=False,  # 使用系统标题栏，最大化行为标准
            debug=True,       # 开启开发者工具，便于调试
        ),
    )
    # 通过命令行参数传递 CSP 配置 (Python API 可能支持也可通过环境变量)
    # 具体参数名可查阅 Shell 构造函数的帮助信息
    shell.run()

if __name__ == "__main__":
    main()

```

---

##  第二步：PyInstaller 打包

在 PowerShell 中执行以下命令，将 Python 脚本打包成单个 exe：

```powershell
# 1. 安装 PyInstaller
pip install pyinstaller

# 2. 打包 (关键参数)
pyinstaller --onefile --windowed --name CorneaViewer launcher.py

```

**参数说明：**

- `--onefile`：生成单个独立的 `.exe` 文件。
- `--windowed`：隐藏控制台窗口，适合 GUI 应用。
- `--name CorneaViewer`：指定生成的 exe 名称。

>  打包完成后，`dist` 文件夹下的 `CorneaViewer.exe` 就是最终产品。你可以把它放到任何地方，拖拽 HTML 文件上去即可运行。

---

## ️ 工作原理

1. **接收参数**：脚本启动时接收拖拽的文件或文件夹路径。
2. **环境隔离**：在系统临时目录创建一个干净的文件夹。
3. **资源复制**：将目标 HTML 及其关联的静态资源复制到临时目录。
4. **安全注入**：向 HTML 的 `<head>` 或 `<body>` 中注入网络安全脚本，限制跨域请求。
5. **启动窗口**：调用 `cornea` 的 Python API 启动本地静态服务并渲染窗口。

---

##  License

本项目基于 MIT License 开源。

