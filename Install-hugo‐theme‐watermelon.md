## 下载`hugo-theme-watermelon`

从GitHub下载主题并将其添加到网站目录: themes

进入你的网站目录并执行以下代码:

```
git clone https://github.com/miiiku/hugo-theme-watermelon ./themes/hugo-theme-watermelon
```

或者你也可以将此存储库作为[Git - 子模块](https://git-scm.com/book/de/v2/Git-Tools-Submodule)，这样将更容易获取这个主题的更新

```
git submodule add https://github.com/miiiku/hugo-theme-watermelon ./themes/hugo-theme-watermelon
```

如果你不是`git`用户也可以从[https://github.com/miiiku/hugo-theme-watermelon/archive/refs/heads/main.zip](https://github.com/miiiku/hugo-theme-watermelon/archive/refs/heads/main.zip)下载压缩包解压到你的网站目录下的`theme`文件夹下并重命名`hugo-theme-watermelon-main`为`hugo-theme-watermelon`。

---

## 应用当前主题为`hugo-theme-watermelon`


```base
echo theme = \"hugo-theme-watermelon\" >> config.toml
```

或者手动编辑`config.toml`文件找到**theme**并设置值为`hugo-theme-watermelon`