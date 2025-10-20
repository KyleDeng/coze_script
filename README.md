# coze_script

## 安装cozepy

```shell
pip install cozepy
```


## 在Linux中使用

在`~/.zshrc`或者`~/.bashrc`中添加如下内容：

```shell
# cozepy
export COZEPY_PATH="$HOME/github/coze_script"
alias shell="python $COZEPY_PATH/shell_translate.py"

```

## 在Windows中使用

在powershell中执行`notepad $PROFILE`，将以下内容添加：

```shell
function shell {
    python "D:\project\coze_script\shell_translate.py" @args
}
```

如果`$PROFILE`文件不存在，可手动创建

`C:\Users\xxx\Documents\PowerShell\Microsoft.PowerShell_profile.ps1`
